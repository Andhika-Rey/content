# Pengantar Kecerdasan Artifisial
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** artificial intelligence, machine learning, deep learning, AI applications, intelligent agents

---

## 1. Pendahuluan

```
PENGANTAR KECERDASAN ARTIFISIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU KECERDASAN ARTIFISIAL (AI)?                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "The science and engineering of making INTELLIGENT MACHINES,  │   │
│  │   especially intelligent computer programs"                     │   │
│  │                                          - John McCarthy (1956) │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  AI = Kemampuan mesin untuk MENIRU perilaku CERDAS        ││   │
│  │  │       manusia seperti:                                     ││   │
│  │  │                                                            ││   │
│  │  │       • Belajar dari pengalaman                           ││   │
│  │  │       • Memahami bahasa                                    ││   │
│  │  │       • Mengenali pola                                     ││   │
│  │  │       • Membuat keputusan                                  ││   │
│  │  │       • Memecahkan masalah                                 ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA AI PENTING UNTUK DATA SCIENCE?                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA    ───────►  AI/ML  ───────►  INSIGHTS & PREDICTIONS     │   │
│  │  (Big Data)       (Algorithms)      (Business Value)           │   │
│  │                                                                  │   │
│  │  AI enables:                                                    │   │
│  │  • Automated pattern discovery                                 │   │
│  │  • Predictive analytics                                        │   │
│  │  • Natural language understanding                              │   │
│  │  • Computer vision                                             │   │
│  │  • Intelligent automation                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami definisi dan sejarah AI                                   │
│  • Mengenal jenis-jenis AI dan hubungannya dengan ML/DL               │
│  • Memahami konsep intelligent agents                                 │
│  • Mengetahui aplikasi AI dalam Data Science                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sejarah Kecerdasan Artifisial

```
SEJARAH KECERDASAN ARTIFISIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIMELINE AI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1943 │ McCulloch & Pitts: Model neuron artifisial pertama    │   │
│  │       │                                                         │   │
│  │  1950 │ Alan Turing: "Computing Machinery and Intelligence"   │   │
│  │       │ → TURING TEST                                          │   │
│  │       │                                                         │   │
│  │  1956 │ ★ DARTMOUTH CONFERENCE ★                              │   │
│  │       │ Istilah "Artificial Intelligence" pertama kali        │   │
│  │       │ (McCarthy, Minsky, Shannon, Rochester)                 │   │
│  │       │                                                         │   │
│  │  1957 │ Frank Rosenblatt: PERCEPTRON                          │   │
│  │       │                                                         │   │
│  │  1966 │ ELIZA: Chatbot pertama (Weizenbaum)                   │   │
│  │       │                                                         │   │
│  │  1969 │ Minsky & Papert: Kritik Perceptron → AI WINTER 1     │   │
│  │       │                                                         │   │
│  │  1980s│ Expert Systems: MYCIN, DENDRAL                        │   │
│  │       │                                                         │   │
│  │  1987 │ AI WINTER 2 (funding cuts)                            │   │
│  │       │                                                         │   │
│  │  1997 │ Deep Blue beats Kasparov (Chess)                      │   │
│  │       │                                                         │   │
│  │  2006 │ Hinton: Deep Learning renaissance                     │   │
│  │       │                                                         │   │
│  │  2012 │ AlexNet wins ImageNet → Deep Learning boom           │   │
│  │       │                                                         │   │
│  │  2016 │ AlphaGo beats Lee Sedol (Go)                          │   │
│  │       │                                                         │   │
│  │  2017 │ Transformers: "Attention is All You Need"            │   │
│  │       │                                                         │   │
│  │  2020+│ GPT-3, ChatGPT, DALL-E, Generative AI era            │   │
│  │       │                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AI WAVES:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hype ▲                                                        │   │
│  │       │    ╱╲              ╱╲                  ╱                │   │
│  │       │   ╱  ╲            ╱  ╲                ╱                 │   │
│  │       │  ╱    ╲          ╱    ╲              ╱                  │   │
│  │       │ ╱      ╲        ╱      ╲            ╱                   │   │
│  │       │╱        ╲______╱        ╲__________╱                    │   │
│  │       └────────────────────────────────────────────────► Time  │   │
│  │       1956    1970s    1980s    1990s    2010s   2020s         │   │
│  │       Birth   Winter1  Expert   Winter2  Deep    GenAI         │   │
│  │                        Systems          Learning               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Hubungan AI, ML, dan Deep Learning

```
HUBUNGAN AI, ML, DAN DEEP LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NESTED RELATIONSHIP:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │               ARTIFICIAL INTELLIGENCE                   │   │   │
│  │  │       (Machines that mimic human intelligence)          │   │   │
│  │  │                                                         │   │   │
│  │  │   ┌─────────────────────────────────────────────────┐   │   │   │
│  │  │   │              MACHINE LEARNING                   │   │   │   │
│  │  │   │      (Machines that learn from data)           │   │   │   │
│  │  │   │                                                 │   │   │   │
│  │  │   │   ┌─────────────────────────────────────────┐   │   │   │   │
│  │  │   │   │           DEEP LEARNING                 │   │   │   │   │
│  │  │   │   │    (Neural networks with many layers)  │   │   │   │   │
│  │  │   │   │                                         │   │   │   │   │
│  │  │   │   │    CNN, RNN, Transformer, GAN          │   │   │   │   │
│  │  │   │   │                                         │   │   │   │   │
│  │  │   │   └─────────────────────────────────────────┘   │   │   │   │
│  │  │   │                                                 │   │   │   │
│  │  │   │   Decision Tree, SVM, Random Forest, etc.      │   │   │   │
│  │  │   │                                                 │   │   │   │
│  │  │   └─────────────────────────────────────────────────┘   │   │   │
│  │  │                                                         │   │   │
│  │  │   Expert Systems, Rule-based, Search algorithms        │   │   │
│  │  │                                                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect       │ AI           │ ML           │ Deep Learning   │    │
│  │───────────────┼──────────────┼──────────────┼─────────────────│    │
│  │  Scope        │ Broadest     │ Subset of AI │ Subset of ML    │    │
│  │  Learning     │ Optional     │ Required     │ Required        │    │
│  │  Data needed  │ Varies       │ Moderate     │ Very large      │    │
│  │  Features     │ Hand-crafted │ Hand-crafted │ Auto-learned    │    │
│  │  Compute      │ Low-High     │ Moderate     │ Very high       │    │
│  │  Interpretable│ Yes          │ Sometimes    │ Often No        │    │
│  │  Example      │ Expert System│ Random Forest│ CNN, GPT        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  DATA SCIENCE INTERSECTION:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      ┌──────────────┐       ┌──────────────┐                   │   │
│  │      │ DATA SCIENCE │       │      AI      │                   │   │
│  │      │              │       │              │                   │   │
│  │      │  Statistics  ├───────┤  ML/DL       │                   │   │
│  │      │  Analytics   │  ML   │  NLP         │                   │   │
│  │      │  Visualization│      │  Computer    │                   │   │
│  │      │              │       │  Vision      │                   │   │
│  │      └──────────────┘       └──────────────┘                   │   │
│  │                                                                  │   │
│  │  Data Science uses AI/ML as core analytical tools             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Jenis-Jenis AI

```
JENIS-JENIS AI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN KEMAMPUAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. NARROW AI (Weak AI / ANI)                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Specialized in ONE task                             │ │   │
│  │     │ • Current state of AI                                 │ │   │
│  │     │ • Examples:                                            │ │   │
│  │     │   - Siri, Alexa (voice assistants)                   │ │   │
│  │     │   - Face recognition                                  │ │   │
│  │     │   - Recommendation systems                            │ │   │
│  │     │   - Self-driving cars                                 │ │   │
│  │     │   - ChatGPT (language tasks)                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. GENERAL AI (Strong AI / AGI)                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Human-level intelligence across ALL tasks           │ │   │
│  │     │ • Can learn ANY intellectual task                     │ │   │
│  │     │ • Does NOT exist yet (hypothetical)                   │ │   │
│  │     │ • Goal of many AI researchers                         │ │   │
│  │     │ • Estimated: decades away (if ever)                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. SUPERINTELLIGENT AI (ASI)                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • SURPASSES human intelligence                        │ │   │
│  │     │ • Theoretical / science fiction                       │ │   │
│  │     │ • Raises ethical concerns                             │ │   │
│  │     │ • Singularity concept                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN FUNGSI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. REACTIVE MACHINES                                           │   │
│  │     • No memory, responds to current input only                │   │
│  │     • Example: Deep Blue (chess)                               │   │
│  │                                                                  │   │
│  │  2. LIMITED MEMORY                                              │   │
│  │     • Can use past data for decisions                         │   │
│  │     • Example: Self-driving cars, chatbots                    │   │
│  │                                                                  │   │
│  │  3. THEORY OF MIND                                              │   │
│  │     • Understands emotions, beliefs, intentions               │   │
│  │     • In research, not achieved yet                            │   │
│  │                                                                  │   │
│  │  4. SELF-AWARE AI                                               │   │
│  │     • Conscious, self-awareness                                │   │
│  │     • Does not exist, hypothetical                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Intelligent Agents

```
INTELLIGENT AGENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS AN INTELLIGENT AGENT?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "An entity that PERCEIVES its environment through SENSORS     │   │
│  │   and acts upon it through ACTUATORS"                          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │              ┌──────────────────┐                         ││   │
│  │  │              │     AGENT        │                         ││   │
│  │  │              │  ┌────────────┐  │                         ││   │
│  │  │   Percepts   │  │ Agent      │  │   Actions              ││   │
│  │  │  ─────────►  │  │ Function   │  │  ─────────►            ││   │
│  │  │   (Sensors)  │  │            │  │  (Actuators)           ││   │
│  │  │              │  └────────────┘  │                         ││   │
│  │  │              └──────────────────┘                         ││   │
│  │  │                       ▲                                    ││   │
│  │  │              ┌────────┴────────┐                          ││   │
│  │  │              │   ENVIRONMENT   │                          ││   │
│  │  │              └─────────────────┘                          ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RATIONAL AGENT:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "An agent that acts to MAXIMIZE its EXPECTED PERFORMANCE      │   │
│  │   measure, given its percepts and knowledge"                   │   │
│  │                                                                  │   │
│  │  Performance depends on:                                        │   │
│  │  • Performance measure (what is success?)                      │   │
│  │  • Agent's prior knowledge                                     │   │
│  │  • Actions available                                           │   │
│  │  • Percept sequence                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLES OF AGENTS:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Agent          │ Sensors       │ Actuators    │ Environment  │    │
│  │─────────────────┼───────────────┼──────────────┼──────────────│    │
│  │  Vacuum Robot   │ Dirt sensor   │ Wheels, suction│ Floor      │    │
│  │  Self-driving   │ Camera, LIDAR │ Steering, brake│ Roads      │    │
│  │  Chatbot        │ Text input    │ Text output  │ Conversation │    │
│  │  Game AI        │ Game state    │ Game moves   │ Game board   │    │
│  │  Trading Bot    │ Market data   │ Buy/sell orders│ Stock market│   │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Types of Agent Architectures

```
TYPES OF AGENT ARCHITECTURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SIMPLE REFLEX AGENT:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Percept ──► [Condition-Action Rules] ──► Action              │   │
│  │                                                                  │   │
│  │   IF condition THEN action                                     │   │
│  │   IF dirty THEN suck                                           │   │
│  │   IF obstacle THEN turn                                        │   │
│  │                                                                  │   │
│  │   ✓ Simple, fast                                               │   │
│  │   ✗ No memory, cannot handle complex situations               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MODEL-BASED REFLEX AGENT:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Percept ──► [Update State] ──► [Rules] ──► Action            │   │
│  │                     ▲                                           │   │
│  │                     │                                           │   │
│  │              [Internal Model]                                  │   │
│  │              (How world works)                                 │   │
│  │                                                                  │   │
│  │   ✓ Maintains internal state (memory)                         │   │
│  │   ✓ Can handle partially observable environments              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. GOAL-BASED AGENT:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Percept ──► [State] ──► [Goal] ──► [Search/Planning] ──► Action│  │
│  │                                                                  │   │
│  │   Has explicit GOALS                                           │   │
│  │   Searches for sequence of actions to reach goal              │   │
│  │                                                                  │   │
│  │   ✓ Flexible, can adapt to new goals                          │   │
│  │   ✗ Computational overhead for planning                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. UTILITY-BASED AGENT:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Percept ──► [State] ──► [Utility Function] ──► Best Action   │   │
│  │                                                                  │   │
│  │   UTILITY = Measure of "happiness" / desirability             │   │
│  │   Choose action that MAXIMIZES expected utility               │   │
│  │                                                                  │   │
│  │   ✓ Handles tradeoffs between goals                           │   │
│  │   ✓ Optimal decisions under uncertainty                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. LEARNING AGENT:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                                                         │   │   │
│  │  │  ┌─────────────┐  feedback  ┌─────────────┐            │   │   │
│  │  │  │   CRITIC    │◄───────────│ PERFORMANCE │◄── Percept │   │   │
│  │  │  └──────┬──────┘            │   ELEMENT   │            │   │   │
│  │  │         │                   └──────┬──────┘            │   │   │
│  │  │         ▼                          │                    │   │   │
│  │  │  ┌─────────────┐  improvements     │ Action            │   │   │
│  │  │  │  LEARNING   │─────────────►─────┘                   │   │   │
│  │  │  │   ELEMENT   │                                        │   │   │
│  │  │  └─────────────┘                                        │   │   │
│  │  │         ▲                                               │   │   │
│  │  │  ┌──────┴──────┐                                        │   │   │
│  │  │  │  PROBLEM    │ (exploration)                          │   │   │
│  │  │  │  GENERATOR  │                                        │   │   │
│  │  │  └─────────────┘                                        │   │   │
│  │  │                                                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  ✓ Improves over time through experience                     │   │
│  │  ✓ Can adapt to changing environments                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. AI Techniques Overview

```
AI TECHNIQUES OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAJOR AI TECHNIQUES:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SEARCH ALGORITHMS                                           │   │
│  │     ├── Uninformed: BFS, DFS, Uniform Cost                     │   │
│  │     └── Informed: A*, Greedy Best-First                        │   │
│  │                                                                  │   │
│  │  2. KNOWLEDGE REPRESENTATION & REASONING                       │   │
│  │     ├── Logic (Propositional, First-Order)                     │   │
│  │     ├── Semantic Networks                                      │   │
│  │     └── Ontologies, Knowledge Graphs                           │   │
│  │                                                                  │   │
│  │  3. MACHINE LEARNING                                            │   │
│  │     ├── Supervised: Classification, Regression                 │   │
│  │     ├── Unsupervised: Clustering, Dimensionality Reduction    │   │
│  │     └── Reinforcement Learning                                 │   │
│  │                                                                  │   │
│  │  4. DEEP LEARNING                                               │   │
│  │     ├── CNN (Computer Vision)                                  │   │
│  │     ├── RNN/LSTM (Sequential Data)                             │   │
│  │     ├── Transformer (NLP, Vision)                              │   │
│  │     └── GAN (Generative)                                       │   │
│  │                                                                  │   │
│  │  5. NATURAL LANGUAGE PROCESSING                                │   │
│  │     ├── Text Classification                                    │   │
│  │     ├── Named Entity Recognition                               │   │
│  │     ├── Machine Translation                                    │   │
│  │     └── Question Answering, Chatbots                           │   │
│  │                                                                  │   │
│  │  6. COMPUTER VISION                                             │   │
│  │     ├── Image Classification                                   │   │
│  │     ├── Object Detection                                       │   │
│  │     ├── Semantic Segmentation                                  │   │
│  │     └── Face Recognition                                       │   │
│  │                                                                  │   │
│  │  7. ROBOTICS & PLANNING                                        │   │
│  │     ├── Motion Planning                                        │   │
│  │     ├── SLAM (Localization & Mapping)                          │   │
│  │     └── Manipulation                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOCUS OF THIS COURSE (AI for Data Science):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ★ Machine Learning (Supervised, Unsupervised)                 │   │
│  │  ★ Deep Learning (Neural Networks)                             │   │
│  │  ★ Natural Language Processing                                 │   │
│  │  ★ Computer Vision basics                                      │   │
│  │  ★ Practical applications in Data Science                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. AI Applications in Data Science

```
AI APPLICATIONS IN DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDUSTRY APPLICATIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FINANCE                                                     │   │
│  │     ├── Fraud detection                                        │   │
│  │     ├── Credit scoring                                         │   │
│  │     ├── Algorithmic trading                                    │   │
│  │     └── Risk assessment                                        │   │
│  │                                                                  │   │
│  │  2. HEALTHCARE                                                  │   │
│  │     ├── Disease diagnosis (X-ray, MRI analysis)               │   │
│  │     ├── Drug discovery                                         │   │
│  │     ├── Patient outcome prediction                            │   │
│  │     └── Personalized medicine                                  │   │
│  │                                                                  │   │
│  │  3. E-COMMERCE / RETAIL                                        │   │
│  │     ├── Recommendation systems                                 │   │
│  │     ├── Customer segmentation                                  │   │
│  │     ├── Demand forecasting                                     │   │
│  │     └── Price optimization                                     │   │
│  │                                                                  │   │
│  │  4. MANUFACTURING                                               │   │
│  │     ├── Predictive maintenance                                 │   │
│  │     ├── Quality control (visual inspection)                   │   │
│  │     ├── Supply chain optimization                             │   │
│  │     └── Process optimization                                   │   │
│  │                                                                  │   │
│  │  5. TRANSPORTATION                                              │   │
│  │     ├── Autonomous vehicles                                    │   │
│  │     ├── Route optimization                                     │   │
│  │     ├── Traffic prediction                                     │   │
│  │     └── Ride-sharing demand                                    │   │
│  │                                                                  │   │
│  │  6. MARKETING                                                   │   │
│  │     ├── Customer churn prediction                              │   │
│  │     ├── Sentiment analysis                                     │   │
│  │     ├── Ad targeting                                           │   │
│  │     └── Campaign optimization                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA SCIENCE WORKFLOW WITH AI:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────┐│   │
│  │  │  Data   │→ │  Data   │→ │ Feature │→ │  Model  │→ │Deploy ││   │
│  │  │Collection│  │Cleaning │  │Engineer │  │Training │  │Monitor││   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └───────┘│   │
│  │                     ↑                         ↑                 │   │
│  │                  AutoML                    ML/DL               │   │
│  │                     ↓                         ↓                 │   │
│  │              AI-assisted             Hyperparameter            │   │
│  │              cleaning                   tuning                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Python AI Ecosystem

```
PYTHON AI ECOSYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PYTHON LIBRARIES FOR AI:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA MANIPULATION:                                             │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  NumPy      : Numerical computing, arrays                 ││   │
│  │  │  Pandas     : Data manipulation, DataFrames               ││   │
│  │  │  Polars     : Fast DataFrame (alternative to Pandas)      ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  MACHINE LEARNING:                                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Scikit-learn : Classic ML algorithms                     ││   │
│  │  │  XGBoost      : Gradient boosting                         ││   │
│  │  │  LightGBM     : Fast gradient boosting                    ││   │
│  │  │  CatBoost     : Categorical boosting                      ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  DEEP LEARNING:                                                 │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  TensorFlow   : Google's DL framework                     ││   │
│  │  │  Keras        : High-level API (in TensorFlow)            ││   │
│  │  │  PyTorch      : Facebook's DL framework                   ││   │
│  │  │  JAX          : Autograd + XLA                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  NLP:                                                           │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  NLTK         : Natural Language Toolkit                  ││   │
│  │  │  spaCy        : Industrial NLP                            ││   │
│  │  │  Transformers : Hugging Face (BERT, GPT, etc.)           ││   │
│  │  │  Gensim       : Topic modeling                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  COMPUTER VISION:                                               │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  OpenCV       : Image processing                          ││   │
│  │  │  Pillow       : Image handling                            ││   │
│  │  │  torchvision  : Vision models (PyTorch)                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMPLE EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.ensemble import RandomForestClassifier           │   │
│  │  from sklearn.model_selection import train_test_split         │   │
│  │  from sklearn.metrics import accuracy_score                   │   │
│  │                                                                  │   │
│  │  # Load data                                                    │   │
│  │  X_train, X_test, y_train, y_test = train_test_split(X, y)   │   │
│  │                                                                  │   │
│  │  # Train model                                                  │   │
│  │  model = RandomForestClassifier()                              │   │
│  │  model.fit(X_train, y_train)                                   │   │
│  │                                                                  │   │
│  │  # Predict & evaluate                                          │   │
│  │  predictions = model.predict(X_test)                          │   │
│  │  print(f"Accuracy: {accuracy_score(y_test, predictions)}")    │   │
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
│  DEFINISI AI:                                                           │
│  • Science of making intelligent machines                             │
│  • Machines that mimic human cognitive functions                      │
│                                                                         │
│  SEJARAH:                                                               │
│  • 1956: Dartmouth Conference - birth of AI                          │
│  • 1997: Deep Blue beats Kasparov                                     │
│  • 2012: AlexNet - Deep Learning revolution                          │
│  • 2020s: Generative AI era (GPT, DALL-E)                            │
│                                                                         │
│  HUBUNGAN AI-ML-DL:                                                     │
│  • AI ⊃ ML ⊃ Deep Learning                                            │
│  • DL is subset of ML, ML is subset of AI                            │
│                                                                         │
│  JENIS AI:                                                              │
│  • Narrow AI (current, specialized)                                  │
│  • General AI (hypothetical)                                          │
│  • Superintelligent AI (theoretical)                                  │
│                                                                         │
│  INTELLIGENT AGENTS:                                                    │
│  • Perceive environment → Act on environment                         │
│  • Types: Simple reflex, Model-based, Goal-based, Utility, Learning │
│                                                                         │
│  AI FOR DATA SCIENCE:                                                   │
│  • ML/DL as core analytical tools                                     │
│  • Applications: Fraud detection, Recommendation, Prediction        │
│                                                                         │
│  PYTHON ECOSYSTEM:                                                      │
│  • scikit-learn, TensorFlow, PyTorch, Transformers                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan definisi Artificial Intelligence menurut John McCarthy!

2. Sebutkan 3 peristiwa penting dalam sejarah AI dan pengaruhnya!

3. Gambarkan hubungan AI, Machine Learning, dan Deep Learning!

4. Apa perbedaan Narrow AI dan General AI? Berikan contoh!

5. Jelaskan komponen dari Intelligent Agent!

6. Sebutkan 5 jenis agent architecture dan karakteristiknya!

7. Berikan 3 contoh aplikasi AI dalam Data Science!
```

---

## 12. Referensi

1. Russell, S. & Norvig, P. - Artificial Intelligence: A Modern Approach
2. Géron, A. - Hands-On Machine Learning with Scikit-Learn and TensorFlow
3. Goodfellow, I. - Deep Learning

---

## 13. Topik Selanjutnya

**Machine Learning Fundamentals**
- Supervised vs Unsupervised Learning
- Model Training Pipeline
- Bias-Variance Tradeoff
