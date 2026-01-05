# Case Study and Advanced Topics
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** case study, simulation project, advanced topics, digital twin, agent-based

---

## 1. Pendahuluan

```
CASE STUDY AND ADVANCED TOPICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERTEMUAN TERAKHIR - INTEGRASI SELURUH MATERI                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pada pertemuan ini kita akan:                                 │   │
│  │                                                                  │   │
│  │  1. Mengerjakan COMPLETE CASE STUDY                            │   │
│  │     Menerapkan seluruh langkah metodologi simulasi             │   │
│  │                                                                  │   │
│  │  2. Membahas ADVANCED TOPICS                                   │   │
│  │     Digital Twin, Agent-Based Simulation, dll.                 │   │
│  │                                                                  │   │
│  │  3. Memberikan REKOMENDASI untuk studi lanjut                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMULATION PROJECT LIFECYCLE:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌──────────────┐  │   │
│  │  │ Problem  │→ │Conceptual │→ │ Computer │→ │ Experiment & │  │   │
│  │  │Definition│  │ Modeling  │  │ Modeling │  │   Analysis   │  │   │
│  │  └──────────┘  └───────────┘  └──────────┘  └──────────────┘  │   │
│  │       ↑                                            │             │   │
│  │       │              V&V Throughout               │             │   │
│  │       └────────────────────────────────────────────┘             │   │
│  │                    Iterate                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Menerapkan metodologi simulasi secara lengkap                      │
│  • Mengenal topik-topik lanjutan dalam simulasi                       │
│  • Memahami arah perkembangan bidang simulasi                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Case Study: Bank Teller System

```
CASE STUDY: BANK TELLER SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBLEM STATEMENT:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah bank cabang memiliki masalah dengan WAKTU TUNGGU       │   │
│  │  nasabah yang terlalu lama. Manajemen ingin mengevaluasi      │   │
│  │  berbagai KONFIGURASI TELLER untuk meningkatkan pelayanan.    │   │
│  │                                                                  │   │
│  │  PERTANYAAN:                                                    │   │
│  │  • Berapa jumlah teller optimal?                               │   │
│  │  • Apakah single queue atau multiple queue lebih baik?        │   │
│  │  • Berapa target service level yang realistis?                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 1: SYSTEM DESCRIPTION                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CURRENT SITUATION:                                             │   │
│  │  • Bank buka: 08:00 - 16:00 (8 jam operasi)                   │   │
│  │  • Jumlah teller saat ini: 3 orang                            │   │
│  │  • Konfigurasi: Single queue, multiple servers               │   │
│  │  • Target: 90% nasabah dilayani dalam < 5 menit              │   │
│  │                                                                  │   │
│  │  LAYOUT:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │   ENTRANCE                                                 ││   │
│  │  │      ↓                                                     ││   │
│  │  │   ○ ○ ○ ○   ──►   [Teller 1]    [Teller 2]    [Teller 3]  ││   │
│  │  │   Queue              ↓              ↓              ↓       ││   │
│  │  │                    EXIT           EXIT           EXIT      ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 2: DATA COLLECTION                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Arrival Data (collected over 5 days):                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Time Period    │ Avg Arrivals/Hour │ Distribution        ││   │
│  │  │─────────────────┼───────────────────┼─────────────────────││   │
│  │  │  08:00 - 10:00  │      25           │ Poisson(25)         ││   │
│  │  │  10:00 - 12:00  │      40           │ Poisson(40)         ││   │
│  │  │  12:00 - 14:00  │      55           │ Poisson(55) (peak) ││   │
│  │  │  14:00 - 16:00  │      30           │ Poisson(30)         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Service Time Data (200 observations):                        │   │
│  │  • Mean: 3.5 minutes                                          │   │
│  │  • Std Dev: 1.8 minutes                                       │   │
│  │  • Best fit: Lognormal(μ=1.15, σ=0.48)                       │   │
│  │  • Goodness-of-fit: K-S p-value = 0.42 (acceptable)          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Case Study: Model Development

```
CASE STUDY: MODEL DEVELOPMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 3: CONCEPTUAL MODEL                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ASSUMPTIONS:                                                   │   │
│  │  • Customers arrive according to non-homogeneous Poisson      │   │
│  │  • Service time follows Lognormal distribution                │   │
│  │  • No customer balking or reneging                            │   │
│  │  • FIFO queue discipline                                       │   │
│  │  • All tellers have same service rate                         │   │
│  │                                                                  │   │
│  │  STATE VARIABLES:                                               │   │
│  │  • Number in queue (Q)                                         │   │
│  │  • Number being served (S)                                     │   │
│  │  • Status of each teller (Busy/Idle)                          │   │
│  │                                                                  │   │
│  │  EVENTS:                                                        │   │
│  │  • Customer Arrival                                            │   │
│  │  • Service Completion                                          │   │
│  │  • Bank Open (initialization)                                 │   │
│  │  • Bank Close (stop arrivals)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────┐                                                 │   │
│  │  │  ARRIVAL  │                                                 │   │
│  │  └─────┬─────┘                                                 │   │
│  │        ▼                                                        │   │
│  │  ┌───────────────┐    YES   ┌─────────────────┐               │   │
│  │  │Teller free?   │ ────────►│ Start service   │               │   │
│  │  └───────────────┘          │ Schedule depart │               │   │
│  │        │ NO                 └─────────────────┘               │   │
│  │        ▼                                                        │   │
│  │  ┌───────────────┐                                             │   │
│  │  │ Join queue    │          ┌─────────────────┐               │   │
│  │  └───────────────┘          │   DEPARTURE     │               │   │
│  │                              └────────┬────────┘               │   │
│  │                                       ▼                         │   │
│  │                              ┌─────────────────┐               │   │
│  │                              │Queue empty?     │               │   │
│  │                              └────────┬────────┘               │   │
│  │                             YES │         │ NO                 │   │
│  │                                 ▼         ▼                    │   │
│  │                           ┌────────┐  ┌────────────┐          │   │
│  │                           │Idle    │  │Serve next  │          │   │
│  │                           │teller  │  │Schedule dep│          │   │
│  │                           └────────┘  └────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 4: VERIFY CONCEPTUAL MODEL                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Face Validity:                                                 │   │
│  │  • Reviewed by bank manager ✓                                  │   │
│  │  • Confirmed assumptions are reasonable ✓                     │   │
│  │  • Flow logic matches actual operations ✓                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Case Study: Implementation

```
CASE STUDY: PYTHON IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 5: COMPUTER MODEL (SimPy):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import simpy                                                   │   │
│  │  import numpy as np                                             │   │
│  │  from scipy import stats                                        │   │
│  │                                                                  │   │
│  │  class BankSimulation:                                          │   │
│  │      def __init__(self, env, num_tellers, service_params):     │   │
│  │          self.env = env                                         │   │
│  │          self.tellers = simpy.Resource(env, num_tellers)       │   │
│  │          self.service_mu, self.service_sigma = service_params  │   │
│  │          self.wait_times = []                                   │   │
│  │          self.queue_lengths = []                                │   │
│  │                                                                  │   │
│  │      def get_arrival_rate(self, current_time):                 │   │
│  │          """Non-homogeneous arrival rate by time of day"""    │   │
│  │          hour = (current_time / 60) % 8  # 0-8 hours           │   │
│  │          if hour < 2: return 25/60      # 08-10                │   │
│  │          elif hour < 4: return 40/60    # 10-12                │   │
│  │          elif hour < 6: return 55/60    # 12-14 (peak)         │   │
│  │          else: return 30/60             # 14-16                │   │
│  │                                                                  │   │
│  │      def service_time(self):                                   │   │
│  │          """Lognormal service time"""                          │   │
│  │          return np.random.lognormal(self.service_mu,           │   │
│  │                                      self.service_sigma)       │   │
│  │                                                                  │   │
│  │      def customer(self, name):                                 │   │
│  │          arrival = self.env.now                                │   │
│  │          with self.tellers.request() as req:                  │   │
│  │              yield req                                         │   │
│  │              wait = self.env.now - arrival                    │   │
│  │              self.wait_times.append(wait)                     │   │
│  │              yield self.env.timeout(self.service_time())      │   │
│  │                                                                  │   │
│  │      def arrival_process(self, run_time):                     │   │
│  │          customer_id = 0                                       │   │
│  │          while self.env.now < run_time:                       │   │
│  │              rate = self.get_arrival_rate(self.env.now)       │   │
│  │              yield self.env.timeout(np.random.exponential(1/rate))│
│  │              customer_id += 1                                  │   │
│  │              self.env.process(self.customer(customer_id))     │   │
│  │              self.queue_lengths.append(len(self.tellers.queue))│   │
│  │                                                                  │   │
│  │  def run_simulation(num_tellers, seed, run_time=480):         │   │
│  │      np.random.seed(seed)                                      │   │
│  │      env = simpy.Environment()                                 │   │
│  │      bank = BankSimulation(env, num_tellers, (1.15, 0.48))    │   │
│  │      env.process(bank.arrival_process(run_time))              │   │
│  │      env.run(until=run_time + 120)  # Clear remaining         │   │
│  │      return {                                                   │   │
│  │          'avg_wait': np.mean(bank.wait_times),                 │   │
│  │          'max_wait': np.max(bank.wait_times),                  │   │
│  │          'pct_under_5': np.mean([w < 5 for w in bank.wait_times])*100,│
│  │          'avg_queue': np.mean(bank.queue_lengths)             │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Case Study: Verification & Validation

```
CASE STUDY: VERIFICATION & VALIDATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 6: VERIFICATION                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Code Review:                                                │   │
│  │     • Walk-through with colleague ✓                            │   │
│  │     • Logic verified against flowchart ✓                      │   │
│  │                                                                  │   │
│  │  2. Trace/Debug:                                                │   │
│  │     • Printed event log for first 10 customers ✓              │   │
│  │     • Verified arrival and departure times ✓                  │   │
│  │                                                                  │   │
│  │  3. Deterministic Test:                                        │   │
│  │     • λ=30/hr, μ=0.5 (2 min service), c=1                     │   │
│  │     • Expected ρ = 30×2/60 = 1.0 (unstable)                   │   │
│  │     • Result: Queue grows indefinitely ✓                      │   │
│  │                                                                  │   │
│  │  4. Extreme Conditions:                                        │   │
│  │     • c=0 tellers → Error (correct) ✓                         │   │
│  │     • λ=0 → No customers served ✓                             │   │
│  │     • c=100 tellers → Near-zero wait ✓                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 7: VALIDATION                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Historical Validation (3 tellers, 5 days real data):         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Metric          │ Real Data │ Model Output │ Difference ││   │
│  │  │──────────────────┼───────────┼──────────────┼────────────││   │
│  │  │  Avg wait (min)  │   4.2     │    4.5       │   +7%      ││   │
│  │  │  Max wait (min)  │   18.3    │    16.8      │   -8%      ││   │
│  │  │  Customers/day   │   312     │    318       │   +2%      ││   │
│  │  │  % under 5 min   │   72%     │    69%       │   -3%      ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  95% CI for difference in avg wait: [-0.8, 1.4]               │   │
│  │  CI contains 0 → No statistically significant difference ✓   │   │
│  │                                                                  │   │
│  │  Sensitivity Analysis:                                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Parameter     │ -10%  │ Base  │ +10%  │ Sensitivity     ││   │
│  │  │────────────────┼───────┼───────┼───────┼─────────────────││   │
│  │  │  Arrival rate  │ 3.2   │ 4.5   │ 6.1   │ HIGH           ││   │
│  │  │  Service time  │ 3.9   │ 4.5   │ 5.2   │ MEDIUM         ││   │
│  │  │  Num tellers   │ 8.1   │ 4.5   │ 2.8   │ HIGH           ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  MODEL VALIDATED ✓                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Case Study: Experiments & Results

```
CASE STUDY: EXPERIMENTS & RESULTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 8: EXPERIMENTAL DESIGN                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Scenarios to Compare:                                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Scenario │ Tellers │ Queue Type  │ Monthly Cost ($)      ││   │
│  │  │───────────┼─────────┼─────────────┼───────────────────────││   │
│  │  │     1     │    3    │ Single      │ 9,000 (baseline)      ││   │
│  │  │     2     │    4    │ Single      │ 12,000                ││   │
│  │  │     3     │    5    │ Single      │ 15,000                ││   │
│  │  │     4     │    4    │ Multiple    │ 12,000                ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Experimental Parameters:                                       │   │
│  │  • Replications: 30 per scenario                              │   │
│  │  • Run length: 480 minutes (8 hours)                          │   │
│  │  • Warm-up: 60 minutes                                         │   │
│  │  • Common Random Numbers: Yes                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 9: RUN EXPERIMENTS                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  results = {}                                                   │   │
│  │  for scenario, config in scenarios.items():                    │   │
│  │      reps = [run_simulation(**config, seed=i)                  │   │
│  │              for i in range(30)]                                │   │
│  │      results[scenario] = analyze_replications(reps)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 10: RESULTS ANALYSIS                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Performance Summary (30 replications, 95% CI):                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ Scenario │Avg Wait│ 95% CI    │% < 5min│ Target Met?     ││   │
│  │  │──────────┼────────┼───────────┼────────┼─────────────────││   │
│  │  │ 1 (3T/S) │ 4.5    │[4.1, 4.9] │  69%   │ NO (< 90%)      ││   │
│  │  │ 2 (4T/S) │ 1.8    │[1.5, 2.1] │  94%   │ YES ✓           ││   │
│  │  │ 3 (5T/S) │ 0.6    │[0.4, 0.8] │  99%   │ YES ✓           ││   │
│  │  │ 4 (4T/M) │ 2.4    │[2.0, 2.8] │  88%   │ NO (< 90%)      ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  KEY FINDINGS:                                                  │   │
│  │  • 3 tellers (current): NOT meeting 90% target                │   │
│  │  • 4 tellers (single Q): MEETS target, cost-effective         │   │
│  │  • 5 tellers: Overkill, 99% < 5min (over-quality)            │   │
│  │  • 4 tellers (multi Q): Slightly worse than single queue     │   │
│  │                                                                  │   │
│  │  Statistical Comparison (Scenario 1 vs 2):                     │   │
│  │  Paired-t CI for difference: [2.3, 3.1] minutes              │   │
│  │  Does NOT contain 0 → Significant improvement ✓               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RECOMMENDATION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ★ RECOMMENDED: Scenario 2 (4 Tellers, Single Queue)          │   │
│  │                                                                  │   │
│  │  • Meets 90% target (94% customers wait < 5 min)              │   │
│  │  • Additional cost: $3,000/month                               │   │
│  │  • Average wait reduced from 4.5 to 1.8 min (60% reduction)   │   │
│  │  • Single queue is fairer and more efficient                   │   │
│  │                                                                  │   │
│  │  Alternative: Add 4th teller only during peak hours (12-14)   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Advanced Topic: Digital Twin

```
ADVANCED TOPIC: DIGITAL TWIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS DIGITAL TWIN?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A virtual replica of a physical system that is continuously  │   │
│  │   updated with REAL-TIME DATA from the actual system"          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  PHYSICAL SYSTEM          DIGITAL TWIN                    ││   │
│  │  │  ┌────────────┐          ┌────────────┐                   ││   │
│  │  │  │            │  Sensors │            │                   ││   │
│  │  │  │  Factory   │◄────────►│ Simulation │                   ││   │
│  │  │  │            │  Actions │   Model    │                   ││   │
│  │  │  └────────────┘          └────────────┘                   ││   │
│  │  │        │                       │                           ││   │
│  │  │        │ Real-time data        │ Predictions              ││   │
│  │  │        ▼                       ▼                           ││   │
│  │  │  ┌─────────────────────────────────────────────────────┐  ││   │
│  │  │  │              IoT Platform / Analytics               │  ││   │
│  │  │  └─────────────────────────────────────────────────────┘  ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRADITIONAL SIMULATION vs DIGITAL TWIN:                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect          │ Traditional Simulation │ Digital Twin      │    │
│  │──────────────────┼────────────────────────┼───────────────────│    │
│  │  Data source     │ Historical data        │ Real-time sensors │    │
│  │  Update freq     │ Periodic/one-time      │ Continuous        │    │
│  │  Purpose         │ Design, planning       │ Monitoring, control│   │
│  │  Connection      │ Offline                │ Online, bi-directional│ │
│  │  Time horizon    │ Future scenarios       │ Now + future      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  APPLICATIONS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Smart Manufacturing (Industry 4.0)                          │   │
│  │  • Smart Cities (traffic, utilities)                          │   │
│  │  • Healthcare (patient monitoring, hospital ops)              │   │
│  │  • Aerospace (aircraft maintenance)                           │   │
│  │  • Supply Chain (real-time visibility)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Advanced Topic: Agent-Based Simulation

```
ADVANCED TOPIC: AGENT-BASED SIMULATION (ABS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS AGENT-BASED SIMULATION?                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Simulation where AUTONOMOUS AGENTS interact with each other  │   │
│  │   and their environment based on RULES and BEHAVIORS"          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                     ENVIRONMENT                            ││   │
│  │  │  ┌─────────────────────────────────────────────────────┐  ││   │
│  │  │  │                                                     │  ││   │
│  │  │  │    [Agent 1]  ←→  [Agent 2]                        │  ││   │
│  │  │  │        ↓              ↑                             │  ││   │
│  │  │  │    [Agent 3]  ←→  [Agent 4]                        │  ││   │
│  │  │  │                                                     │  ││   │
│  │  │  └─────────────────────────────────────────────────────┘  ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Emergent behavior arises from agent interactions              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DES vs ABS:                                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect           │ DES                    │ ABS               │    │
│  │───────────────────┼────────────────────────┼───────────────────│    │
│  │  Focus            │ Processes, events      │ Agents, behaviors │    │
│  │  Control          │ Centralized            │ Decentralized     │    │
│  │  Entities         │ Passive                │ Active, autonomous│    │
│  │  View             │ Top-down               │ Bottom-up         │    │
│  │  Emergence        │ Designed               │ Emergent          │    │
│  │  Best for         │ Queueing, operations   │ Social, ecological│    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  AGENT CHARACTERISTICS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • AUTONOMOUS: Makes own decisions                             │   │
│  │  • HETEROGENEOUS: Different attributes, behaviors             │   │
│  │  • REACTIVE: Responds to environment                          │   │
│  │  • PROACTIVE: Goal-directed                                    │   │
│  │  • SOCIAL: Interacts with other agents                        │   │
│  │  • ADAPTIVE: Learns and changes behavior                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPLICATIONS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Epidemic modeling (COVID-19 spread)                        │   │
│  │  • Traffic simulation (vehicle behavior)                      │   │
│  │  • Market dynamics (traders, consumers)                       │   │
│  │  • Social phenomena (opinion spread, crowd behavior)         │   │
│  │  • Ecology (predator-prey, ecosystem)                        │   │
│  │                                                                  │   │
│  │  Tools: NetLogo, Mesa (Python), AnyLogic, GAMA                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Future of Simulation

```
FUTURE OF SIMULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EMERGING TRENDS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. AI AND MACHINE LEARNING INTEGRATION                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • ML for input modeling (learn distributions from data)│ │   │
│  │     │ • Reinforcement learning for optimization             │ │   │
│  │     │ • Neural networks as surrogate models                 │ │   │
│  │     │ • Automated model building                            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. CLOUD AND PARALLEL SIMULATION                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Massive parallel replications in cloud              │ │   │
│  │     │ • Simulation-as-a-Service (SaaS)                      │ │   │
│  │     │ • Distributed simulation for large-scale systems     │ │   │
│  │     │ • GPU-accelerated simulation                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. VIRTUAL AND AUGMENTED REALITY                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Immersive 3D visualization                          │ │   │
│  │     │ • VR for training simulations                         │ │   │
│  │     │ • AR for digital twin visualization                   │ │   │
│  │     │ • Interactive what-if analysis                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. LOW-CODE / NO-CODE PLATFORMS                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Drag-and-drop model building                        │ │   │
│  │     │ • Natural language model specification               │ │   │
│  │     │ • Democratization of simulation                       │ │   │
│  │     │ • Citizen developers                                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. HYBRID SIMULATION                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Combining DES + System Dynamics + Agent-Based       │ │   │
│  │     │ • Multi-method modeling                               │ │   │
│  │     │ • Multi-scale (micro, meso, macro)                   │ │   │
│  │     │ • AnyLogic, Simio support hybrid                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CAREER PATHS IN SIMULATION:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Simulation Analyst / Engineer                               │   │
│  │  • Operations Research Analyst                                 │   │
│  │  • Digital Twin Developer                                      │   │
│  │  • Data Scientist (with simulation focus)                     │   │
│  │  • Supply Chain Analyst                                        │   │
│  │  • Healthcare Operations Specialist                           │   │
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
│  CASE STUDY METHODOLOGY:                                                │
│  1. Problem definition                                                │
│  2. System description & data collection                              │
│  3. Conceptual model development                                      │
│  4. Computer model implementation                                     │
│  5. Verification & validation                                         │
│  6. Experimental design                                               │
│  7. Run experiments                                                   │
│  8. Analyze results                                                   │
│  9. Make recommendations                                              │
│                                                                         │
│  BANK CASE STUDY RESULT:                                                │
│  • 4 tellers (single queue) meets 90% target                        │
│  • Better than 3 tellers, more cost-effective than 5                 │
│  • Single queue outperforms multiple queue                           │
│                                                                         │
│  ADVANCED TOPICS:                                                       │
│  • Digital Twin: Real-time simulation with live data                 │
│  • Agent-Based: Autonomous agents, emergent behavior                 │
│  • AI Integration: ML for input, RL for optimization                │
│  • Hybrid Simulation: Combining DES + SD + ABS                       │
│                                                                         │
│  FUTURE TRENDS:                                                         │
│  • Cloud simulation, VR/AR, low-code platforms                       │
│  • Integration with IoT, AI, big data                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Sebutkan 9 langkah metodologi studi simulasi!

2. Pada case study bank, mengapa 4 teller lebih baik dari 5 teller?

3. Jelaskan perbedaan Digital Twin dengan Traditional Simulation!

4. Apa yang dimaksud dengan Agent-Based Simulation?

5. Sebutkan 3 karakteristik agent dalam ABS!

6. Jelaskan apa itu Hybrid Simulation!

7. Sebutkan 3 tren masa depan dalam bidang simulasi!
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis
2. Banks, J. - Discrete-Event System Simulation
3. Borshchev, A. - The Big Book of Simulation Modeling
4. Macal, C. & North, M. - Agent-Based Modeling and Simulation

---

## 13. Penutup

```
PENUTUP MATA KULIAH PEMODELAN DAN SIMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selamat! Anda telah menyelesaikan mata kuliah                        │
│  PEMODELAN DAN SIMULASI                                                 │
│                                                                         │
│  ══════════════════════════════════════════════════════════════════    │
│                                                                         │
│  RINGKASAN MATERI YANG DIPELAJARI:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pertemuan  1: Pengantar Pemodelan dan Simulasi                │   │
│  │  Pertemuan  2: Probabilitas dan Statistik untuk Simulasi       │   │
│  │  Pertemuan  3: Random Number Generation                        │   │
│  │  Pertemuan  4: Discrete Event Simulation                       │   │
│  │  Pertemuan  5: Queueing Systems                                │   │
│  │  Pertemuan  6: Input Modeling                                  │   │
│  │  Pertemuan  7: Output Analysis                                 │   │
│  │  Pertemuan  8: Verification and Validation                     │   │
│  │  Pertemuan  9: Simulation Optimization                         │   │
│  │  Pertemuan 10: Case Study and Advanced Topics                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPETENSI YANG DICAPAI:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Memahami konsep dasar pemodelan dan simulasi                │   │
│  │  ✓ Menguasai teori probabilitas dan statistik untuk simulasi  │   │
│  │  ✓ Mampu generate dan test random numbers                     │   │
│  │  ✓ Memahami Discrete Event Simulation dan queueing            │   │
│  │  ✓ Mampu melakukan input modeling dan distribution fitting   │   │
│  │  ✓ Menguasai output analysis dan confidence intervals         │   │
│  │  ✓ Memahami verification dan validation                       │   │
│  │  ✓ Mengenal teknik simulation optimization                    │   │
│  │  ✓ Mampu melaksanakan studi simulasi lengkap                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOOLS YANG DIPELAJARI:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Python (SimPy, NumPy, SciPy)                                │   │
│  │  • Statistical analysis libraries                              │   │
│  │  • Commercial tools (Arena, Simio, AnyLogic) - overview       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REKOMENDASI UNTUK STUDI LANJUT:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Pelajari commercial simulation software                    │   │
│  │  2. Eksplorasi agent-based modeling (NetLogo, Mesa)           │   │
│  │  3. Dalami stochastic processes dan queueing theory           │   │
│  │  4. Pelajari optimization techniques lebih dalam              │   │
│  │  5. Ikuti perkembangan Digital Twin dan Industry 4.0          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ══════════════════════════════════════════════════════════════════    │
│                                                                         │
│  "Simulation is the process of designing a model of a real system    │
│   and conducting experiments with this model for the purpose of      │
│   understanding the behavior of the system or evaluating various     │
│   strategies for the operation of the system."                        │
│                                              - Shannon (1975)         │
│                                                                         │
│  ══════════════════════════════════════════════════════════════════    │
│                                                                         │
│  Terima kasih telah mengikuti mata kuliah ini dengan baik.            │
│  Semoga ilmu yang dipelajari bermanfaat untuk karir dan               │
│  pengembangan diri Anda.                                               │
│                                                                         │
│                               Dr. Rd. Rohmat Saedudin, S.T., M.T.     │
│                               Dosen Pengampu                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
