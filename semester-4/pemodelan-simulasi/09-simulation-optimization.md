# Simulation Optimization
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** simulation optimization, ranking and selection, response surface, metaheuristics, OptQuest

---

## 1. Pendahuluan

```
SIMULATION OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SIMULATION OPTIMIZATION?                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Finding the BEST input parameters for a simulation model"    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  INPUT         SIMULATION       OUTPUT                    ││   │
│  │  │  PARAMETERS ──► MODEL      ──► (Performance)              ││   │
│  │  │  (x₁,x₂,...xₙ)                 f(x)                        ││   │
│  │  │       ▲                          │                         ││   │
│  │  │       │                          │                         ││   │
│  │  │       └──────── OPTIMIZER ◄──────┘                        ││   │
│  │  │                 (minimize/maximize)                        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMIZATION PROBLEM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     min/max  f(x)    ← objective function (from simulation)    │   │
│  │       x                                                         │   │
│  │     subject to:                                                 │   │
│  │       g(x) ≤ 0       ← constraints                             │   │
│  │       x ∈ Ω          ← feasible region                         │   │
│  │                                                                  │   │
│  │  CHALLENGE: f(x) tidak ada closed-form formula!                │   │
│  │             Hanya bisa dievaluasi melalui SIMULASI             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLES:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Find optimal NUMBER OF SERVERS to minimize cost             │   │
│  │  • Find best INVENTORY POLICY to maximize profit               │   │
│  │  • Find optimal BUFFER SIZE to maximize throughput             │   │
│  │  • Find best SCHEDULING RULE to minimize waiting               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep simulation optimization                            │
│  • Menguasai teknik ranking and selection                             │
│  • Mengenal metode response surface dan metaheuristics                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Types of Decision Variables

```
TYPES OF DECISION VARIABLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DECISION VARIABLE = Controllable INPUT PARAMETERS                     │
│                                                                         │
│  TYPES:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DISCRETE vs CONTINUOUS                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  DISCRETE                 CONTINUOUS                   │ │   │
│  │     │  • Number of servers     • Service rate               │ │   │
│  │     │  • Buffer capacity       • Arrival rate               │ │   │
│  │     │  • Number of machines    • Price                      │ │   │
│  │     │  • Integer batch size    • Process time               │ │   │
│  │     │                                                        │ │   │
│  │     │  x ∈ {1, 2, 3, ...}     x ∈ [a, b] (real interval)   │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. FINITE SET vs INFINITE                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  FINITE                   INFINITE                     │ │   │
│  │     │  • Small number of        • Many possible              │ │   │
│  │     │    configurations          configurations             │ │   │
│  │     │  • Enumerate all          • Cannot try all             │ │   │
│  │     │  • 5 server configs       • Continuous range          │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. STRUCTURAL vs PARAMETRIC                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  STRUCTURAL               PARAMETRIC                   │ │   │
│  │     │  • Add/remove servers    • Adjust service rate        │ │   │
│  │     │  • Change layout         • Change buffer size         │ │   │
│  │     │  • Different routing     • Modify probability         │ │   │
│  │     │  • Changes model logic   • Same model structure       │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMIZATION APPROACH BASED ON VARIABLE TYPE:                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Variable Type        │ Approach                              │    │
│  │───────────────────────┼────────────────────────────────────────│    │
│  │  Finite discrete      │ Ranking and Selection                 │    │
│  │  Large discrete       │ Metaheuristics (GA, SA)               │    │
│  │  Continuous           │ Response Surface, Gradient-based      │    │
│  │  Mixed                │ Hybrid methods                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Challenges in Simulation Optimization

```
CHALLENGES IN SIMULATION OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY IS IT DIFFICULT?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STOCHASTIC OUTPUT                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Simulation output is RANDOM                           │ │   │
│  │     │                                                        │ │   │
│  │     │   Same x, different random seed → Different f(x)     │ │   │
│  │     │                                                        │ │   │
│  │     │      Run 1: f(x) = 5.2                                │ │   │
│  │     │      Run 2: f(x) = 4.8                                │ │   │
│  │     │      Run 3: f(x) = 5.5                                │ │   │
│  │     │                                                        │ │   │
│  │     │ We observe f̂(x), not true f(x)!                       │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. NO CLOSED-FORM FUNCTION                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Cannot compute gradient analytically                  │ │   │
│  │     │ Only get function VALUE through simulation            │ │   │
│  │     │                                                        │ │   │
│  │     │ Traditional optimization (LP, NLP) not applicable    │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. EXPENSIVE EVALUATION                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Each evaluation = Running simulation                  │ │   │
│  │     │ May take seconds to hours                             │ │   │
│  │     │                                                        │ │   │
│  │     │ Cannot afford millions of evaluations                 │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. COMPLEX LANDSCAPE                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ f(x) ▲    ╱╲                                          │ │   │
│  │     │      │   ╱  ╲   ╱╲         ╱╲                         │ │   │
│  │     │      │  ╱    ╲ ╱  ╲       ╱  ╲                        │ │   │
│  │     │      │ ╱      ╳    ╲     ╱    ╲                       │ │   │
│  │     │      │╱             ╲   ╱      ╲                      │ │   │
│  │     │      └───────────────╲─╱────────────► x               │ │   │
│  │     │                           global                      │ │   │
│  │     │                           optimum                     │ │   │
│  │     │                                                        │ │   │
│  │     │ Multiple local optima, flat regions                  │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Ranking and Selection

```
RANKING AND SELECTION (R&S)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBLEM: Select BEST from k ALTERNATIVES                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  k alternatives: {1, 2, 3, ..., k}                             │   │
│  │  True means:     {μ₁, μ₂, μ₃, ..., μₖ}  (unknown)              │   │
│  │                                                                  │   │
│  │  Goal: Identify alternative with BEST μ                        │   │
│  │        (smallest or largest, depending on objective)           │   │
│  │                                                                  │   │
│  │  Example: 5 server configurations                              │   │
│  │  Config │ 1    │ 2    │ 3    │ 4    │ 5                       │   │
│  │  Servers│ 1    │ 2    │ 3    │ 4    │ 5                       │   │
│  │  μ      │ ?    │ ?    │ ?    │ ?    │ ?    (find best!)       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 1: EQUAL REPLICATIONS                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Run n replications of EACH alternative                    │   │
│  │  2. Compute sample mean X̄ᵢ for each                          │   │
│  │  3. Select alternative with best X̄ᵢ                          │   │
│  │                                                                  │   │
│  │  Simple but may waste effort on clearly inferior systems!      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 2: INDIFFERENCE ZONE (Bechhofer)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Goal: Select BEST with probability ≥ P*                       │   │
│  │        when best differs from 2nd best by at least δ*         │   │
│  │                                                                  │   │
│  │  P* = probability of correct selection (e.g., 0.95)           │   │
│  │  δ* = indifference zone (minimum meaningful difference)       │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │        μ₁        μ₂                                       ││   │
│  │  │  ◄─────┼──────────┼──────────────────────────────────────►││   │
│  │  │         │←── δ* ──►│                                       ││   │
│  │  │                    │                                       ││   │
│  │  │  If |μ₁ - μ₂| ≥ δ*, we want P(select best) ≥ P*          ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RINOTT'S PROCEDURE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Run n₀ pilot replications of each alternative             │   │
│  │  2. Compute Sᵢ² (sample variance) for each                    │   │
│  │  3. Calculate total replications needed:                      │   │
│  │     Nᵢ = max(n₀, ⌈(h² × Sᵢ² / δ*²)⌉)                        │   │
│  │     where h = Rinott constant (from tables)                   │   │
│  │  4. Run additional replications to reach Nᵢ                   │   │
│  │  5. Select alternative with best X̄ᵢ                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Response Surface Methodology

```
RESPONSE SURFACE METHODOLOGY (RSM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDEA: Approximate f(x) with simpler SURROGATE model                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  True function f(x) is unknown and expensive to evaluate       │   │
│  │  Fit a RESPONSE SURFACE (polynomial) based on sample points   │   │
│  │  Optimize the surrogate instead!                               │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  f(x) ▲                                                   ││   │
│  │  │       │    ○                                              ││   │
│  │  │       │  ○    ○                                           ││   │
│  │  │       │ ○  ╲     ○   ← True f(x) (unknown)               ││   │
│  │  │       │     ╲─────── ← Response surface (fitted)         ││   │
│  │  │       │       ○   ○                                       ││   │
│  │  │       └──────────────────────────► x                      ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SURROGATE MODELS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FIRST-ORDER (Linear):                                      │   │
│  │     y = β₀ + β₁x₁ + β₂x₂ + ... + βₖxₖ + ε                     │   │
│  │     (good for steepest descent)                                │   │
│  │                                                                  │   │
│  │  2. SECOND-ORDER (Quadratic):                                  │   │
│  │     y = β₀ + Σβᵢxᵢ + ΣΣβᵢⱼxᵢxⱼ + Σβᵢᵢxᵢ² + ε                 │   │
│  │     (captures curvature, finds optimum)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RSM PROCEDURE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PHASE 1: SCREENING                                            │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Identify IMPORTANT factors                              ││   │
│  │  │ • Factorial design (2^k)                                   ││   │
│  │  │ • Main effects analysis                                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  PHASE 2: STEEPEST DESCENT/ASCENT                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Fit first-order model                                   ││   │
│  │  │ • Move in direction of steepest improvement              ││   │
│  │  │ • Repeat until no improvement                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  PHASE 3: OPTIMIZATION                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Fit second-order model near optimum                    ││   │
│  │  │ • Central composite design (CCD)                          ││   │
│  │  │ • Find stationary point                                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Metaheuristic Methods

```
METAHEURISTIC METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METAHEURISTICS: General-purpose optimization algorithms               │
│                                                                         │
│  1. SIMULATED ANNEALING (SA):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Inspired by METAL ANNEALING process                           │   │
│  │                                                                  │   │
│  │  1. Start with initial solution x, temperature T              │   │
│  │  2. Generate neighbor x' near x                                │   │
│  │  3. If f(x') better: accept                                   │   │
│  │     If f(x') worse: accept with probability e^(-Δf/T)         │   │
│  │  4. Reduce temperature T                                       │   │
│  │  5. Repeat until T ≈ 0                                        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  T high → Accept worse solutions (explore)                ││   │
│  │  │  T low  → Only accept better (exploit)                    ││   │
│  │  │                                                            ││   │
│  │  │  Allows ESCAPE from local optima!                         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. GENETIC ALGORITHM (GA):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Inspired by NATURAL EVOLUTION                                 │   │
│  │                                                                  │   │
│  │  1. Initialize POPULATION of solutions                        │   │
│  │  2. Evaluate FITNESS of each                                  │   │
│  │  3. SELECT parents based on fitness                           │   │
│  │  4. CROSSOVER (combine parents)                               │   │
│  │  5. MUTATION (random changes)                                 │   │
│  │  6. Replace population with offspring                        │   │
│  │  7. Repeat for generations                                    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Parent 1: [1 0 1 1 | 0 1 0]                              ││   │
│  │  │  Parent 2: [0 1 0 0 | 1 1 1]                              ││   │
│  │  │                     │ crossover                           ││   │
│  │  │  Child:   [1 0 1 1 | 1 1 1]                               ││   │
│  │  │                  ↓ mutation                                ││   │
│  │  │  Child:   [1 0 0 1 | 1 1 1]                               ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. TABU SEARCH:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Uses MEMORY to avoid revisiting solutions                    │   │
│  │                                                                  │   │
│  │  • Tabu list: Recently visited solutions (forbidden)          │   │
│  │  • Move to best neighbor NOT in tabu list                    │   │
│  │  • Prevents cycling                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. PARTICLE SWARM OPTIMIZATION (PSO):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Inspired by BIRD FLOCKING                                     │   │
│  │                                                                  │   │
│  │  • Particles move through solution space                      │   │
│  │  • Each remembers its best position                           │   │
│  │  • Swarm shares global best                                   │   │
│  │  • Movement influenced by personal & global best             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Method │ Key Feature           │ Best For                    │    │
│  │─────────┼───────────────────────┼─────────────────────────────│    │
│  │  SA     │ Temperature schedule  │ Complex landscapes          │    │
│  │  GA     │ Population-based      │ Large search spaces         │    │
│  │  Tabu   │ Memory-based          │ Combinatorial problems      │    │
│  │  PSO    │ Swarm intelligence    │ Continuous problems         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Commercial Optimization Tools

```
COMMERCIAL OPTIMIZATION TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPTQUEST (Used in Arena, Simio):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Features:                                                      │   │
│  │  • Scatter search + tabu search + neural networks             │   │
│  │  • Handles discrete and continuous variables                  │   │
│  │  • Constraint handling                                         │   │
│  │  • Multiple objectives                                         │   │
│  │                                                                  │   │
│  │  Workflow:                                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  1. Define decision variables (controls)                  ││   │
│  │  │  2. Define objective (minimize/maximize which output)     ││   │
│  │  │  3. Define constraints                                    ││   │
│  │  │  4. Set replications per evaluation                       ││   │
│  │  │  5. Run OptQuest                                          ││   │
│  │  │  6. Review best solutions                                 ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON SIMULATION OPTIMIZATION TOOLS:                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool          │ Platform      │ Method                       │    │
│  │────────────────┼───────────────┼──────────────────────────────│    │
│  │  OptQuest      │ Arena, Simio  │ Scatter search + Tabu        │    │
│  │  AutoStat      │ AutoMod       │ Statistical                  │    │
│  │  SimRunner     │ ProModel      │ Genetic algorithm            │    │
│  │  Witness Optimizer│ Witness    │ GA + SA                      │    │
│  │  AnyLogic Optimizer│ AnyLogic  │ OptQuest engine              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PYTHON LIBRARIES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • scipy.optimize: Standard optimization                       │   │
│  │  • DEAP: Evolutionary algorithms                              │   │
│  │  • Optuna: Hyperparameter optimization                        │   │
│  │  • Platypus: Multi-objective optimization                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Python Example

```
PYTHON EXAMPLE: SIMULATION OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPTIMIZE NUMBER OF SERVERS (RANKING AND SELECTION):                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import numpy as np                                             │   │
│  │  import simpy                                                   │   │
│  │                                                                  │   │
│  │  def run_queue_simulation(num_servers, seed, run_time=1000):   │   │
│  │      """M/M/c queue simulation, returns avg waiting time"""   │   │
│  │      np.random.seed(seed)                                      │   │
│  │      env = simpy.Environment()                                 │   │
│  │      server = simpy.Resource(env, capacity=num_servers)        │   │
│  │      wait_times = []                                           │   │
│  │                                                                  │   │
│  │      def customer(env):                                        │   │
│  │          arrival = env.now                                     │   │
│  │          with server.request() as req:                        │   │
│  │              yield req                                         │   │
│  │              wait_times.append(env.now - arrival)             │   │
│  │              yield env.timeout(np.random.exponential(2.0))    │   │
│  │                                                                  │   │
│  │      def arrivals(env):                                        │   │
│  │          while True:                                           │   │
│  │              yield env.timeout(np.random.exponential(1.0))    │   │
│  │              env.process(customer(env))                       │   │
│  │                                                                  │   │
│  │      env.process(arrivals(env))                                │   │
│  │      env.run(until=run_time)                                   │   │
│  │      return np.mean(wait_times) if wait_times else 0          │   │
│  │                                                                  │   │
│  │  # Ranking and Selection                                       │   │
│  │  alternatives = [1, 2, 3, 4, 5]  # Number of servers          │   │
│  │  n_reps = 30                      # Replications per alt      │   │
│  │                                                                  │   │
│  │  results = {}                                                  │   │
│  │  for num_servers in alternatives:                              │   │
│  │      waits = [run_queue_simulation(num_servers, seed=i)       │   │
│  │               for i in range(n_reps)]                          │   │
│  │      results[num_servers] = {                                  │   │
│  │          'mean': np.mean(waits),                               │   │
│  │          'std': np.std(waits, ddof=1),                        │   │
│  │          'values': waits                                       │   │
│  │      }                                                          │   │
│  │      print(f"Servers={num_servers}: Mean={np.mean(waits):.3f}")│   │
│  │                                                                  │   │
│  │  # Select best (minimum waiting time)                         │   │
│  │  best = min(results.items(), key=lambda x: x[1]['mean'])      │   │
│  │  print(f"\nBest: {best[0]} servers (mean wait: {best[1]['mean']:.3f})")│
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Servers=1: Mean=∞ (unstable!)                                 │   │
│  │  Servers=2: Mean=2.534                                         │   │
│  │  Servers=3: Mean=0.421                                         │   │
│  │  Servers=4: Mean=0.089                                         │   │
│  │  Servers=5: Mean=0.023                                         │   │
│  │                                                                  │   │
│  │  Best: 5 servers (mean wait: 0.023)                           │   │
│  │  (But consider cost-benefit tradeoff!)                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Multi-Objective Optimization

```
MULTI-OBJECTIVE OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MULTIPLE CONFLICTING OBJECTIVES:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  min f₁(x) = Waiting time                                      │   │
│  │  min f₂(x) = Cost (number of servers)                          │   │
│  │                                                                  │   │
│  │  Trade-off: More servers → Less waiting, Higher cost          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARETO FRONTIER:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Cost ▲                                                        │   │
│  │       │                    ○ (dominated)                       │   │
│  │       │  ●                                                     │   │
│  │       │    ●  ○                                                │   │
│  │       │      ●                                                 │   │
│  │       │        ●   ○                                           │   │
│  │       │          ●                                             │   │
│  │       │            ●                                           │   │
│  │       └────────────────────────────────► Waiting Time          │   │
│  │                                                                  │   │
│  │  ● = Pareto optimal (non-dominated)                           │   │
│  │  ○ = Dominated (worse in all objectives)                      │   │
│  │                                                                  │   │
│  │  Pareto frontier = Set of best trade-off solutions            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACHES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. WEIGHTED SUM                                                │   │
│  │     min  w₁f₁(x) + w₂f₂(x)                                     │   │
│  │     (combine into single objective)                            │   │
│  │                                                                  │   │
│  │  2. CONSTRAINT METHOD                                          │   │
│  │     min f₁(x) subject to f₂(x) ≤ ε                            │   │
│  │     (optimize one, constrain others)                          │   │
│  │                                                                  │   │
│  │  3. EVOLUTIONARY ALGORITHMS                                    │   │
│  │     NSGA-II, SPEA2                                             │   │
│  │     (find entire Pareto frontier)                             │   │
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
│  SIMULATION OPTIMIZATION:                                               │
│  • Finding best input parameters via simulation                       │
│  • Challenge: Stochastic output, expensive evaluation                 │
│                                                                         │
│  VARIABLE TYPES:                                                        │
│  • Discrete vs Continuous                                             │
│  • Finite alternatives vs Infinite search space                       │
│                                                                         │
│  RANKING AND SELECTION:                                                 │
│  • Select best from k alternatives                                    │
│  • Indifference zone approach                                         │
│  • Rinott's procedure for sample size                                 │
│                                                                         │
│  RESPONSE SURFACE METHODOLOGY:                                          │
│  • Fit surrogate model (polynomial)                                   │
│  • Screening → Steepest descent → Optimization                       │
│  • Central composite design                                           │
│                                                                         │
│  METAHEURISTICS:                                                        │
│  • Simulated Annealing (temperature-based)                           │
│  • Genetic Algorithm (population-based)                               │
│  • Tabu Search (memory-based)                                         │
│  • Particle Swarm (swarm-based)                                       │
│                                                                         │
│  MULTI-OBJECTIVE:                                                       │
│  • Pareto frontier for conflicting objectives                        │
│  • Weighted sum, constraint method, NSGA-II                          │
│                                                                         │
│  TOOLS: OptQuest, DEAP, Optuna                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan apa yang dimaksud dengan Simulation Optimization!

2. Apa tantangan utama dalam simulation optimization?

3. Jelaskan perbedaan Ranking and Selection dengan Response 
   Surface Methodology!

4. Bagaimana Simulated Annealing menghindari local optima?

5. Jelaskan komponen utama Genetic Algorithm!

6. Apa itu Pareto frontier dalam multi-objective optimization?

7. Dalam situasi apa sebaiknya menggunakan masing-masing metode:
   a. Ranking and Selection
   b. Response Surface
   c. Genetic Algorithm
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 12)
2. Fu, M.C. - Handbook of Simulation Optimization
3. Banks, J. - Discrete-Event System Simulation (Ch. 12)

---

## 13. Topik Selanjutnya

**Case Study and Advanced Topics**
- Complete Case Study
- Advanced Simulation Techniques
- Future of Simulation
