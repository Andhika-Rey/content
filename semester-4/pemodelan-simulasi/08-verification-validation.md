# Verification and Validation
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** verification, validation, V&V, credibility, face validity, sensitivity analysis

---

## 1. Pendahuluan

```
VERIFICATION AND VALIDATION (V&V)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA V&V PENTING?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "All models are WRONG, but some are USEFUL"                   │   │
│  │                                    - George Box                │   │
│  │                                                                  │   │
│  │  Simulasi yang TIDAK VALID → KEPUTUSAN YANG SALAH             │   │
│  │                                                                  │   │
│  │  V&V adalah proses membangun KEPERCAYAAN (credibility)        │   │
│  │  terhadap model simulasi                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFICATION vs VALIDATION:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────────┐│  │
│  │  │                                                             ││  │
│  │  │  REAL       CONCEPTUAL      COMPUTER       SIMULATION     ││  │
│  │  │  SYSTEM ──► MODEL       ──► MODEL     ──► OUTPUT          ││  │
│  │  │            (Logic)         (Code)         (Results)        ││  │
│  │  │                                                             ││  │
│  │  │      │                          │                           ││  │
│  │  │      │     VERIFICATION ────────┘                           ││  │
│  │  │      │     "Building the model RIGHT"                       ││  │
│  │  │      │     (Code implements logic correctly)                ││  │
│  │  │      │                                                       ││  │
│  │  │      └─────────── VALIDATION                                ││  │
│  │  │                   "Building the RIGHT model"                ││  │
│  │  │                   (Model represents reality)                ││  │
│  │  │                                                             ││  │
│  │  └─────────────────────────────────────────────────────────────┘│  │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SUMMARY:                                                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect       │ VERIFICATION     │ VALIDATION                 │    │
│  │───────────────┼──────────────────┼────────────────────────────│    │
│  │  Question     │ Is the code      │ Is the model              │    │
│  │               │ correct?         │ correct?                   │    │
│  │  Focus        │ Internal logic   │ External reality          │    │
│  │  Comparison   │ Concept vs Code  │ Model vs System           │    │
│  │  Responsibility│ Modeler         │ Modeler + Domain Expert   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep verification dan validation                        │
│  • Menguasai teknik-teknik V&V                                        │
│  • Mampu membangun model yang kredibel                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Model Development Process

```
MODEL DEVELOPMENT PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  V&V THROUGHOUT THE SIMULATION LIFECYCLE:                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────┐                                               │   │
│  │  │ REAL SYSTEM │                                               │   │
│  │  └──────┬──────┘                                               │   │
│  │         │ Analysis                                             │   │
│  │         ▼                                                      │   │
│  │  ┌─────────────────┐         ┌─────────────────────────────┐  │   │
│  │  │ CONCEPTUAL      │         │ FACE VALIDATION             │  │   │
│  │  │ MODEL           │◄────────│ Does logic make sense?      │  │   │
│  │  │ (Flowcharts,    │         │ Expert review               │  │   │
│  │  │  assumptions)   │         └─────────────────────────────┘  │   │
│  │  └──────┬──────────┘                                          │   │
│  │         │ Programming                                         │   │
│  │         ▼                                                      │   │
│  │  ┌─────────────────┐         ┌─────────────────────────────┐  │   │
│  │  │ COMPUTER MODEL  │         │ VERIFICATION                │  │   │
│  │  │ (Code)          │◄────────│ Code review, debugging      │  │   │
│  │  │                 │         │ Testing                     │  │   │
│  │  └──────┬──────────┘         └─────────────────────────────┘  │   │
│  │         │ Execution                                           │   │
│  │         ▼                                                      │   │
│  │  ┌─────────────────┐         ┌─────────────────────────────┐  │   │
│  │  │ SIMULATION      │         │ VALIDATION                  │  │   │
│  │  │ OUTPUT          │◄────────│ Compare with real system    │  │   │
│  │  │                 │         │ Statistical tests           │  │   │
│  │  └─────────────────┘         └─────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ITERATIVE PROCESS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      ┌──────────────────────────────────────────────┐          │   │
│  │      │                                              │          │   │
│  │      ▼                                              │          │   │
│  │  ┌───────┐      ┌────────┐      ┌───────┐      ┌───┴───┐      │   │
│  │  │Develop│ ──►  │  V&V   │ ──►  │ Issues│ ──►  │Modify │      │   │
│  │  │ Model │      │        │      │ Found?│      │ Model │      │   │
│  │  └───────┘      └────────┘      └───────┘      └───────┘      │   │
│  │                                    │ No                        │   │
│  │                                    ▼                           │   │
│  │                              ┌───────────┐                     │   │
│  │                              │   USE     │                     │   │
│  │                              │   MODEL   │                     │   │
│  │                              └───────────┘                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Verification Techniques

```
VERIFICATION TECHNIQUES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GOAL: Ensure computer program correctly implements conceptual model   │
│                                                                         │
│  TECHNIQUES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CODE REVIEW / STRUCTURED WALK-THROUGH                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Have others review the code                         │ │   │
│  │     │ • Explain logic line-by-line                          │ │   │
│  │     │ • "Fresh eyes" catch errors                           │ │   │
│  │     │ • Peer programming                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. DEBUGGING AND TRACING                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Step through code with debugger                     │ │   │
│  │     │ • Print intermediate values                           │ │   │
│  │     │ • Check state at each event                           │ │   │
│  │     │                                                        │ │   │
│  │     │ print(f"Event: {event_type} at time {clock}")        │ │   │
│  │     │ print(f"  Queue: {num_in_queue}, Server: {status}")  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. SIMPLIFIED TEST CASES / HAND CALCULATION                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Run simple scenarios that can be verified manually │ │   │
│  │     │ • Compare simulation output with hand calculation     │ │   │
│  │     │                                                        │ │   │
│  │     │ Example: Single arrival, single service               │ │   │
│  │     │ Expected: No waiting, service completes at time X    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. DETERMINISTIC RUNS                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Use FIXED (constant) input values                   │ │   │
│  │     │ • Remove randomness temporarily                       │ │   │
│  │     │ • Verify logic with predictable inputs                │ │   │
│  │     │                                                        │ │   │
│  │     │ interarrival = 10  # constant                         │ │   │
│  │     │ service = 5        # constant                         │ │   │
│  │     │ → Utilization should be exactly 50%                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. ANIMATION/VISUALIZATION                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Watch simulation visually                           │ │   │
│  │     │ • See entities flow through system                    │ │   │
│  │     │ • Detect obvious errors                               │ │   │
│  │     │ • Many tools: Arena, Simio, AnyLogic                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  6. MODULAR TESTING                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Test each module/component separately               │ │   │
│  │     │ • Unit tests for individual functions                 │ │   │
│  │     │ • Integration testing                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Validation Techniques

```
VALIDATION TECHNIQUES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GOAL: Ensure model adequately represents real system for study purpose│
│                                                                         │
│  TYPES OF VALIDATION:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FACE VALIDITY                                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Does model LOOK reasonable to experts?              │ │   │
│  │     │ • Ask domain experts to review                        │ │   │
│  │     │ • Check assumptions, logic, structure                 │ │   │
│  │     │ • "Does this make sense?"                             │ │   │
│  │     │                                                        │ │   │
│  │     │ WHO: System experts, stakeholders, managers           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. RESULTS VALIDATION                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Compare model OUTPUT with REAL SYSTEM data          │ │   │
│  │     │ • Statistical comparison                              │ │   │
│  │     │ • Most convincing form of validation                  │ │   │
│  │     │                                                        │ │   │
│  │     │ Compare:                                               │ │   │
│  │     │ • Throughput                                          │ │   │
│  │     │ • Waiting times                                       │ │   │
│  │     │ • Utilization                                         │ │   │
│  │     │ • Queue lengths                                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. HISTORICAL DATA VALIDATION                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Run model with HISTORICAL INPUTS                    │ │   │
│  │     │ • Compare output with HISTORICAL OUTPUTS              │ │   │
│  │     │ • "If we had used the model then..."                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. EXTREME CONDITION TESTING                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Test behavior under EXTREME inputs                 │ │   │
│  │     │ • Does model behave reasonably?                       │ │   │
│  │     │                                                        │ │   │
│  │     │ Examples:                                              │ │   │
│  │     │ • λ = 0 → No output (correct?)                        │ │   │
│  │     │ • λ → ∞ → Queue explodes (correct?)                   │ │   │
│  │     │ • μ = 0 → No service (correct?)                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. SENSITIVITY ANALYSIS                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Vary input parameters                               │ │   │
│  │     │ • Does output change in expected direction?           │ │   │
│  │     │                                                        │ │   │
│  │     │ If λ increases → Waiting time should increase        │ │   │
│  │     │ If μ increases → Waiting time should decrease        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  6. TURING TEST                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Show experts: real data AND simulation data        │ │   │
│  │     │ • Can they distinguish which is which?               │ │   │
│  │     │ • If NO → Model is good!                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Statistical Validation

```
STATISTICAL VALIDATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMPARING MODEL OUTPUT WITH REAL DATA:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  H₀: Model output = Real system output                        │   │
│  │  H₁: Model output ≠ Real system output                        │   │
│  │                                                                  │   │
│  │  If FAIL TO REJECT H₀ → Model is adequate                     │   │
│  │  If REJECT H₀ → Model needs improvement                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METHODS:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CONFIDENCE INTERVAL APPROACH                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Build CI for difference: μ_model - μ_real             │ │   │
│  │     │                                                        │ │   │
│  │     │ If CI contains 0 → No significant difference         │ │   │
│  │     │                                                        │ │   │
│  │     │ Example:                                               │ │   │
│  │     │ Real system avg wait: 5.0 min                         │ │   │
│  │     │ Model avg wait: 4.8 min                               │ │   │
│  │     │ 95% CI for diff: [-0.5, 0.9]                          │ │   │
│  │     │ Contains 0 → Model is adequate                        │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. HYPOTHESIS TESTING                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ t-test for means                                      │ │   │
│  │     │ Chi-square for distributions                         │ │   │
│  │     │ K-S test for continuous data                         │ │   │
│  │     │                                                        │ │   │
│  │     │ p-value > α → Fail to reject → Model OK              │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. GRAPHICAL COMPARISON                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Y ▲                                                   │ │   │
│  │     │   │    ○ Model                                        │ │   │
│  │     │   │    × Real                                         │ │   │
│  │     │   │  ○×   ○×                                          │ │   │
│  │     │   │    ○×    ○×                                       │ │   │
│  │     │   └──────────────────► Time                           │ │   │
│  │     │                                                        │ │   │
│  │     │ Visual inspection of patterns                        │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CAUTION:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • "Fail to reject H₀" ≠ "Model is correct"                   │   │
│  │  • Low power can fail to detect differences                   │   │
│  │  • Large samples may detect trivial differences               │   │
│  │  • Focus on PRACTICAL significance, not just statistical      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sensitivity Analysis

```
SENSITIVITY ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS SENSITIVITY ANALYSIS?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Studying how OUTPUT varies when INPUT parameters change"     │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Parameter ─┬─► -10% ──► Output₁                          ││   │
│  │  │  (base)     ├─► base ──► Output₂                          ││   │
│  │  │             └─► +10% ──► Output₃                          ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PURPOSE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. VALIDATION: Does model react correctly to changes?        │   │
│  │  2. ROBUSTNESS: How sensitive is model to input uncertainty? │   │
│  │  3. INSIGHT: Which parameters matter most?                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ONE-AT-A-TIME (OAT)                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Vary ONE parameter, hold others constant            │ │   │
│  │     │ • Simple to implement                                 │ │   │
│  │     │ • May miss interactions                               │ │   │
│  │     │                                                        │ │   │
│  │     │ Parameter │ -20%  │ Base  │ +20%   │ Effect           │ │   │
│  │     │───────────┼───────┼───────┼────────┼──────────────────│ │   │
│  │     │ λ         │ 3.2   │ 4.5   │ 6.1    │ High             │ │   │
│  │     │ μ         │ 5.1   │ 4.5   │ 3.9    │ Medium           │ │   │
│  │     │ c         │ 4.4   │ 4.5   │ 4.5    │ Low              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. TORNADO DIAGRAM                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  Parameter λ  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│                       │ │   │
│  │     │  Parameter μ  │▓▓▓▓▓▓▓▓▓│                             │ │   │
│  │     │  Parameter c  │▓▓▓▓│                                   │ │   │
│  │     │               ◄────────────────► Output range         │ │   │
│  │     │                                                        │ │   │
│  │     │  Shows which parameters have MOST IMPACT               │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. FACTORIAL DESIGN                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Vary multiple parameters simultaneously             │ │   │
│  │     │ • Detect INTERACTIONS                                 │ │   │
│  │     │ • 2^k design for k factors                            │ │   │
│  │     │                                                        │ │   │
│  │     │ 2² design (2 factors, 2 levels each):                │ │   │
│  │     │ Run 1: λ=low, μ=low                                   │ │   │
│  │     │ Run 2: λ=low, μ=high                                  │ │   │
│  │     │ Run 3: λ=high, μ=low                                  │ │   │
│  │     │ Run 4: λ=high, μ=high                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Model Documentation

```
MODEL DOCUMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY DOCUMENTATION IS ESSENTIAL:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Supports CREDIBILITY                                        │   │
│  │  • Enables REPLICATION                                         │   │
│  │  • Facilitates MAINTENANCE and MODIFICATION                   │   │
│  │  • Helps KNOWLEDGE TRANSFER                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHAT TO DOCUMENT:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROBLEM STATEMENT                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • What is being modeled?                              │ │   │
│  │     │ • What questions are we trying to answer?             │ │   │
│  │     │ • What are the objectives?                            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. ASSUMPTIONS                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • All simplifying assumptions                         │ │   │
│  │     │ • Rationale for each assumption                       │ │   │
│  │     │ • Limitations                                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. MODEL LOGIC                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Flowcharts                                          │ │   │
│  │     │ • Event descriptions                                  │ │   │
│  │     │ • State variables                                     │ │   │
│  │     │ • Decision rules                                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. INPUT DATA                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data sources                                        │ │   │
│  │     │ • Input distributions                                 │ │   │
│  │     │ • Parameter values                                    │ │   │
│  │     │ • How inputs were fitted                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. V&V ACTIVITIES                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Tests performed                                     │ │   │
│  │     │ • Results of validation                               │ │   │
│  │     │ • Expert reviews                                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  6. EXPERIMENTAL DESIGN                                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Scenarios tested                                    │ │   │
│  │     │ • Number of replications                              │ │   │
│  │     │ • Run length                                          │ │   │
│  │     │ • Warm-up period                                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  7. RESULTS AND CONCLUSIONS                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Output measures                                     │ │   │
│  │     │ • Statistical analysis                                │ │   │
│  │     │ • Recommendations                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Credibility Assessment

```
CREDIBILITY ASSESSMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BUILDING MODEL CREDIBILITY:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Credibility = Confidence that model is GOOD ENOUGH           │   │
│  │                for its intended purpose                        │   │
│  │                                                                  │   │
│  │  Note: Models can NEVER be proven "valid"                      │   │
│  │        Only that they are NOT INVALID                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FACTORS AFFECTING CREDIBILITY:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STAKEHOLDER INVOLVEMENT                                    │   │
│  │     • Include decision-makers throughout                      │   │
│  │     • Regular reviews and feedback                            │   │
│  │     • Buy-in from users                                       │   │
│  │                                                                  │   │
│  │  2. DOCUMENTATION                                              │   │
│  │     • Complete, clear documentation                           │   │
│  │     • Transparent assumptions                                 │   │
│  │     • Reproducible methods                                    │   │
│  │                                                                  │   │
│  │  3. V&V EVIDENCE                                               │   │
│  │     • Multiple validation techniques                          │   │
│  │     • Statistical comparison with real data                  │   │
│  │     • Expert endorsement                                      │   │
│  │                                                                  │   │
│  │  4. SENSITIVITY ANALYSIS                                       │   │
│  │     • Understanding of key parameters                        │   │
│  │     • Robustness of conclusions                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CREDIBILITY CHECKLIST:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Item                              │ Done? │ Evidence         │    │
│  │────────────────────────────────────┼───────┼──────────────────│    │
│  │  Face validity by experts          │  □    │                  │    │
│  │  Code review/walk-through          │  □    │                  │    │
│  │  Deterministic testing             │  □    │                  │    │
│  │  Extreme condition testing         │  □    │                  │    │
│  │  Historical data validation        │  □    │                  │    │
│  │  Sensitivity analysis              │  □    │                  │    │
│  │  Statistical comparison            │  □    │                  │    │
│  │  Animation review                  │  □    │                  │    │
│  │  Documentation complete            │  □    │                  │    │
│  │  Stakeholder approval              │  □    │                  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Common V&V Mistakes

```
COMMON V&V MISTAKES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MISTAKES TO AVOID:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SKIPPING V&V                                                │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ "No time for V&V, need results fast"              │  │   │
│  │     │ ✓ V&V is ESSENTIAL, not optional                    │  │   │
│  │     │   Invalid model → Wrong decisions → Bigger costs   │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  2. V&V ONLY AT THE END                                        │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ Build complete model, then validate                │  │   │
│  │     │ ✓ V&V throughout development                         │  │   │
│  │     │   Earlier detection = Easier fix                     │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  3. VALIDATING AGAINST WRONG DATA                              │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ Using same data for input AND validation          │  │   │
│  │     │ ✓ Use INDEPENDENT data for validation                │  │   │
│  │     │   Or use portion not used for input modeling         │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  4. OVER-FITTING                                                │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ Tweaking model until it matches ONE dataset       │  │   │
│  │     │ ✓ Model should generalize to NEW data               │  │   │
│  │     │   Cross-validation if possible                       │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  5. NO DOCUMENTATION                                            │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ "I know the model, no need to write it down"      │  │   │
│  │     │ ✓ Document for credibility and reproducibility       │  │   │
│  │     │   Others (and future you) need it                    │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  6. IGNORING EXPERT FEEDBACK                                   │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ ✗ "Experts don't understand simulation"              │  │   │
│  │     │ ✓ Domain experts know the REAL SYSTEM               │  │   │
│  │     │   Their input is invaluable                         │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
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
│  VERIFICATION vs VALIDATION:                                            │
│  • Verification: "Building the model RIGHT" (code correct)            │
│  • Validation: "Building the RIGHT model" (represents reality)        │
│                                                                         │
│  VERIFICATION TECHNIQUES:                                               │
│  • Code review, structured walk-through                               │
│  • Debugging, tracing                                                 │
│  • Simplified test cases, hand calculation                            │
│  • Deterministic runs                                                 │
│  • Animation                                                          │
│                                                                         │
│  VALIDATION TECHNIQUES:                                                 │
│  • Face validity (expert review)                                      │
│  • Results validation (compare with real data)                       │
│  • Historical data validation                                         │
│  • Extreme condition testing                                          │
│  • Sensitivity analysis                                               │
│  • Turing test                                                        │
│                                                                         │
│  STATISTICAL VALIDATION:                                                │
│  • Confidence interval for difference                                 │
│  • Hypothesis testing (t-test, chi-square)                           │
│  • Focus on practical significance                                    │
│                                                                         │
│  SENSITIVITY ANALYSIS:                                                  │
│  • One-at-a-time, tornado diagram, factorial design                  │
│  • Identify key parameters                                            │
│                                                                         │
│  CREDIBILITY:                                                           │
│  • Built through V&V, documentation, stakeholder involvement         │
│  • Cannot prove validity, only absence of invalidity                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan Verification dan Validation!

2. Sebutkan 5 teknik verification!

3. Apa itu Face Validity dan bagaimana melakukannya?

4. Jelaskan penggunaan historical data untuk validation!

5. Bagaimana melakukan Sensitivity Analysis dengan One-at-a-Time?

6. Apa yang dimaksud dengan Tornado Diagram?

7. Sebutkan isi dokumentasi model yang diperlukan untuk credibility!
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 5)
2. Sargent, R.G. - Verification and Validation of Simulation Models
3. Banks, J. - Discrete-Event System Simulation (Ch. 10)

---

## 13. Topik Selanjutnya

**Simulation Optimization**
- Optimization via Simulation
- Ranking and Selection
- Response Surface Methodology
