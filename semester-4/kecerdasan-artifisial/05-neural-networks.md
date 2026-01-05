# Neural Networks
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** neural networks, perceptron, mlp, activation function, backpropagation, gradient descent

---

## 1. Pendahuluan

```
NEURAL NETWORKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU NEURAL NETWORK?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A computing system inspired by BIOLOGICAL NEURAL NETWORKS    │   │
│  │   of the brain, consisting of interconnected nodes (neurons)  │   │
│  │   that learn to perform tasks by processing data"             │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  BIOLOGICAL NEURON          ARTIFICIAL NEURON              ││   │
│  │  │                                                            ││   │
│  │  │      ╭───╮                      x₁ ──┐                    ││   │
│  │  │  ───►│   │                      x₂ ──┼──► Σ ──► f() ──► y ││   │
│  │  │  ───►│ ● │───►               x₃ ──┘     │               ││   │
│  │  │  ───►│   │                              ▲               ││   │
│  │  │      ╰───╯                         weights              ││   │
│  │  │   Dendrites  Axon              (w₁, w₂, w₃)              ││   │
│  │  │                                                            ││   │
│  │  │  Receives → Processes → Outputs                           ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHY NEURAL NETWORKS?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Universal approximators (can learn any function)           │   │
│  │  • Automatic feature learning (no manual engineering)         │   │
│  │  • Handle complex, non-linear relationships                   │   │
│  │  • State-of-the-art for images, text, speech                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar neural network dan perceptron                 │
│  • Menguasai activation functions dan perannya                         │
│  • Memahami backpropagation dan gradient descent                       │
│  • Mampu membangun neural network sederhana dengan Python             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Perceptron

```
PERCEPTRON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINGLE PERCEPTRON (1957 - Frank Rosenblatt):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  The simplest neural network - single neuron                   │   │
│  │                                                                  │   │
│  │             x₁ ────┐                                            │   │
│  │                  w₁│                                            │   │
│  │             x₂ ────┼──► [Σ + b] ──► [Step] ──► ŷ               │   │
│  │                  w₂│       ↑                                    │   │
│  │             x₃ ────┘       │                                    │   │
│  │                  w₃       bias                                  │   │
│  │                                                                  │   │
│  │  FORMULA:                                                       │   │
│  │  z = Σ(wᵢxᵢ) + b = w₁x₁ + w₂x₂ + w₃x₃ + b                    │   │
│  │                                                                  │   │
│  │  OUTPUT:                                                        │   │
│  │  ŷ = step(z) = { 1  if z ≥ 0                                   │   │
│  │                { 0  if z < 0                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GEOMETRIC INTERPRETATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Perceptron finds a LINEAR DECISION BOUNDARY                   │   │
│  │                                                                  │   │
│  │    X₂ ▲                                                        │   │
│  │       │    ○ ○ ○                                               │   │
│  │       │  ○ ○ ○ ○      Class 1 (output = 1)                    │   │
│  │       │ ○ ○ ╲                                                  │   │
│  │       │──────╲─────── w₁x₁ + w₂x₂ + b = 0                     │   │
│  │       │ × × × ╲                                                │   │
│  │       │  × × × ×      Class 0 (output = 0)                    │   │
│  │       │    × × × ×                                             │   │
│  │       └──────────────────────────────────► X₁                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERCEPTRON LEARNING ALGORITHM:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  For each training sample (x, y):                              │   │
│  │    1. Make prediction: ŷ = step(wx + b)                       │   │
│  │    2. Update weights if wrong:                                 │   │
│  │       w = w + η(y - ŷ)x                                       │   │
│  │       b = b + η(y - ŷ)                                        │   │
│  │                                                                  │   │
│  │  η = learning rate (step size)                                 │   │
│  │                                                                  │   │
│  │  Converges if data is LINEARLY SEPARABLE                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LIMITATION - XOR PROBLEM:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  XOR (non-linearly separable):                                 │   │
│  │                                                                  │   │
│  │    X₂ ▲                                                        │   │
│  │     1 │  ○         ×                                           │   │
│  │       │                    No single line can                  │   │
│  │       │                    separate ○ from ×!                  │   │
│  │     0 │  ×         ○                                           │   │
│  │       └──────────────► X₁                                      │   │
│  │          0         1                                           │   │
│  │                                                                  │   │
│  │  Solution: MULTIPLE LAYERS (MLP)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Multilayer Perceptron (MLP)

```
MULTILAYER PERCEPTRON (MLP)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARCHITECTURE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    INPUT         HIDDEN          HIDDEN          OUTPUT        │   │
│  │    LAYER         LAYER 1         LAYER 2         LAYER         │   │
│  │                                                                  │   │
│  │     (x₁)──────────●───────────────●──────────────(ŷ₁)          │   │
│  │          ╲       ╱│╲             ╱│╲            ╱              │   │
│  │           ╲     ╱ │ ╲           ╱ │ ╲          ╱               │   │
│  │     (x₂)───╲───●──┼──●─────────●──┼──●────────(ŷ₂)             │   │
│  │             ╲ ╱   │   ╲       ╱   │   ╲      ╱                 │   │
│  │              ╳    │    ╲     ╱    │    ╲    ╱                  │   │
│  │             ╱ ╲   │     ╲   ╱     │     ╲  ╱                   │   │
│  │     (x₃)───╱───●──┘      ╲─╱      └──────●────────(ŷ₃)         │   │
│  │          ╱      ╲        ╳╱        ╲    ╱                      │   │
│  │         ╱        ●──────╱────────────●─╱                       │   │
│  │     (x₄)──────────╲────╱                                       │   │
│  │                                                                  │   │
│  │    4 neurons    4 neurons        3 neurons     3 neurons       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGY:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • INPUT LAYER: Receives input features                       │   │
│  │  • HIDDEN LAYER: Intermediate processing layers               │   │
│  │  • OUTPUT LAYER: Produces final prediction                    │   │
│  │  • NEURONS: Processing units in each layer                    │   │
│  │  • WEIGHTS: Connections between neurons (learnable)           │   │
│  │  • BIAS: Added to each neuron (learnable)                     │   │
│  │  • DEPTH: Number of layers                                     │   │
│  │  • WIDTH: Number of neurons per layer                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORWARD PROPAGATION:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Layer 1 (Hidden):                                              │   │
│  │    z₁ = W₁ · x + b₁                                            │   │
│  │    a₁ = f(z₁)          ← activation function                  │   │
│  │                                                                  │   │
│  │  Layer 2 (Hidden):                                              │   │
│  │    z₂ = W₂ · a₁ + b₂                                           │   │
│  │    a₂ = f(z₂)                                                  │   │
│  │                                                                  │   │
│  │  Layer 3 (Output):                                              │   │
│  │    z₃ = W₃ · a₂ + b₃                                           │   │
│  │    ŷ = g(z₃)           ← output activation                    │   │
│  │                                                                  │   │
│  │  x → [Layer 1] → [Layer 2] → [Layer 3] → ŷ                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Activation Functions

```
ACTIVATION FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY ACTIVATION FUNCTIONS?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Without activation: Network = just linear transformation     │   │
│  │                                                                  │   │
│  │  z = W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂) = Wx + b      │   │
│  │                                                                  │   │
│  │  Activation functions add NON-LINEARITY                        │   │
│  │  → Network can learn complex patterns!                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON ACTIVATION FUNCTIONS:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SIGMOID (σ)                                                 │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ f(z) = 1/(1 + e^(-z))                 │                 │   │
│  │     │                                        │                 │   │
│  │     │  1  │        ──────────               │                 │   │
│  │     │ 0.5 │      ╱                          │                 │   │
│  │     │  0  │ ────╱                           │                 │   │
│  │     │     └────────────────► z               │                 │   │
│  │     │ Range: (0, 1)                         │                 │   │
│  │     │ Use: Output layer for binary class   │                 │   │
│  │     │ Problem: Vanishing gradient           │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. TANH                                                        │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ f(z) = (e^z - e^(-z))/(e^z + e^(-z)) │                 │   │
│  │     │                                        │                 │   │
│  │     │  1  │        ──────────               │                 │   │
│  │     │  0  │──────╱                          │                 │   │
│  │     │ -1  │                                  │                 │   │
│  │     │     └────────────────► z               │                 │   │
│  │     │ Range: (-1, 1)                        │                 │   │
│  │     │ Zero-centered (better than sigmoid)  │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. ReLU (Rectified Linear Unit) ★ MOST USED                  │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ f(z) = max(0, z)                      │                 │   │
│  │     │                                        │                 │   │
│  │     │     │              ╱                  │                 │   │
│  │     │     │            ╱                    │                 │   │
│  │     │     │──────────╱                      │                 │   │
│  │     │     └────────────────► z               │                 │   │
│  │     │ Range: [0, ∞)                         │                 │   │
│  │     │ Simple, fast, no vanishing gradient  │                 │   │
│  │     │ Problem: "Dying ReLU" (always 0)     │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  4. LEAKY ReLU                                                  │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ f(z) = max(αz, z)   where α ≈ 0.01   │                 │   │
│  │     │                                        │                 │   │
│  │     │     │              ╱                  │                 │   │
│  │     │  ──╱│            ╱                    │                 │   │
│  │     │     │          ╱                      │                 │   │
│  │     │     └────────────────► z               │                 │   │
│  │     │ Fixes dying ReLU problem             │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  5. SOFTMAX (Output layer for multi-class)                    │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ f(zᵢ) = e^(zᵢ) / Σⱼ e^(zⱼ)           │                 │   │
│  │     │                                        │                 │   │
│  │     │ Converts logits to PROBABILITIES     │                 │   │
│  │     │ Sum of all outputs = 1               │                 │   │
│  │     │                                        │                 │   │
│  │     │ Example: [2.0, 1.0, 0.1]              │                 │   │
│  │     │       → [0.66, 0.24, 0.10]            │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHOOSING ACTIVATION:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Layer        │ Task              │ Activation                │    │
│  │───────────────┼───────────────────┼───────────────────────────│    │
│  │  Hidden       │ Any               │ ReLU (default)            │    │
│  │  Output       │ Binary class      │ Sigmoid                   │    │
│  │  Output       │ Multi-class       │ Softmax                   │    │
│  │  Output       │ Regression        │ Linear (none)             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Loss Functions

```
LOSS FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS LOSS FUNCTION?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Measures how WRONG the model's predictions are"              │   │
│  │                                                                  │   │
│  │  Goal: MINIMIZE the loss by adjusting weights                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOR REGRESSION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MEAN SQUARED ERROR (MSE)                                   │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ L = (1/n) Σ(yᵢ - ŷᵢ)²                 │                 │   │
│  │     │                                        │                 │   │
│  │     │ • Penalizes large errors more         │                 │   │
│  │     │ • Sensitive to outliers               │                 │   │
│  │     │ • Most common for regression          │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. MEAN ABSOLUTE ERROR (MAE)                                  │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ L = (1/n) Σ|yᵢ - ŷᵢ|                  │                 │   │
│  │     │                                        │                 │   │
│  │     │ • Robust to outliers                  │                 │   │
│  │     │ • Not differentiable at 0             │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOR CLASSIFICATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BINARY CROSS-ENTROPY                                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ L = -Σ[y·log(ŷ) + (1-y)·log(1-ŷ)]    │                 │   │
│  │     │                                        │                 │   │
│  │     │ • For binary classification           │                 │   │
│  │     │ • Used with sigmoid output            │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. CATEGORICAL CROSS-ENTROPY                                  │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ L = -Σᵢ Σⱼ yᵢⱼ·log(ŷᵢⱼ)               │                 │   │
│  │     │                                        │                 │   │
│  │     │ • For multi-class classification      │                 │   │
│  │     │ • Used with softmax output            │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  INTUITION:                                                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Correct prediction (y=1, ŷ=0.9):                         ││   │
│  │  │  Loss = -log(0.9) = 0.105  (small loss ✓)                ││   │
│  │  │                                                            ││   │
│  │  │  Wrong prediction (y=1, ŷ=0.1):                           ││   │
│  │  │  Loss = -log(0.1) = 2.303  (large loss ✗)                ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Gradient Descent

```
GRADIENT DESCENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCEPT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Optimization algorithm that finds MINIMUM of loss function  │   │
│  │   by iteratively moving in the direction of steepest descent" │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Loss ▲                                                    ││   │
│  │  │       │ ╲                                                  ││   │
│  │  │       │  ○ ← Start here                                   ││   │
│  │  │       │   ╲                                                ││   │
│  │  │       │    ○ ← Move downhill                              ││   │
│  │  │       │     ╲                                              ││   │
│  │  │       │      ○                                             ││   │
│  │  │       │       ╲___○___ ← MINIMUM (goal)                   ││   │
│  │  │       │                ╱                                   ││   │
│  │  │       │               ╱                                    ││   │
│  │  │       └────────────────────────────────► Weights (w)      ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UPDATE RULE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  w_new = w_old - η × ∂L/∂w                                     │   │
│  │                                                                  │   │
│  │  Where:                                                         │   │
│  │  • η = learning rate (step size)                               │   │
│  │  • ∂L/∂w = gradient (direction of steepest ascent)            │   │
│  │  • Negative sign → move opposite to gradient (descent)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES OF GRADIENT DESCENT:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BATCH GRADIENT DESCENT                                     │   │
│  │     • Uses ALL training data for each update                  │   │
│  │     • Slow for large datasets                                 │   │
│  │     • Stable convergence                                       │   │
│  │                                                                  │   │
│  │  2. STOCHASTIC GRADIENT DESCENT (SGD)                         │   │
│  │     • Uses ONE sample for each update                         │   │
│  │     • Very fast but noisy                                     │   │
│  │     • May oscillate around minimum                            │   │
│  │                                                                  │   │
│  │  3. MINI-BATCH GRADIENT DESCENT ★ MOST COMMON                 │   │
│  │     • Uses BATCH of samples (e.g., 32, 64, 128)              │   │
│  │     • Balance between speed and stability                     │   │
│  │     • Works well with GPU parallelization                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEARNING RATE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  η TOO SMALL                    η TOO LARGE                    │   │
│  │  ┌─────────────┐               ┌─────────────┐                 │   │
│  │  │     ╲       │               │     ╲   ╱   │                 │   │
│  │  │      ○      │               │      ○      │                 │   │
│  │  │       ○     │               │   ╱   ○╲    │                 │   │
│  │  │        ○    │               │  ○      ○   │                 │   │
│  │  │         ○   │               │   ╲    ╱    │                 │   │
│  │  │          ○  │               │     ╲╱      │                 │   │
│  │  │           ● │               │    Diverge! │                 │   │
│  │  └─────────────┘               └─────────────┘                 │   │
│  │  Converges but                 Overshoots, may                 │   │
│  │  very slow                     never converge                  │   │
│  │                                                                  │   │
│  │  Typical values: 0.001, 0.01, 0.1                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Backpropagation

```
BACKPROPAGATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS BACKPROPAGATION?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Algorithm to compute GRADIENTS of loss with respect to      │   │
│  │   all weights by applying CHAIN RULE backwards through network"│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TWO PHASES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FORWARD PASS: Compute predictions                          │   │
│  │                                                                  │   │
│  │     x → [Layer 1] → [Layer 2] → [Layer 3] → ŷ → Loss          │   │
│  │     ─────────────────────────────────────────────►             │   │
│  │                                                                  │   │
│  │  2. BACKWARD PASS: Compute gradients                           │   │
│  │                                                                  │   │
│  │     ∂L/∂W₁ ← [Layer 1] ← [Layer 2] ← [Layer 3] ← ∂L/∂ŷ       │   │
│  │     ◄─────────────────────────────────────────────             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHAIN RULE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  For nested functions: y = f(g(x))                             │   │
│  │                                                                  │   │
│  │  dy/dx = dy/dg × dg/dx (chain rule)                           │   │
│  │                                                                  │   │
│  │  Example: Simple Network                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  x ──►[z=wx+b]──►[a=σ(z)]──►[L=loss(a,y)]                ││   │
│  │  │                                                            ││   │
│  │  │  To find ∂L/∂w:                                           ││   │
│  │  │                                                            ││   │
│  │  │  ∂L/∂w = ∂L/∂a × ∂a/∂z × ∂z/∂w                           ││   │
│  │  │                                                            ││   │
│  │  │  Chain: Loss → Activation → Linear → Weight               ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BACKPROP EXAMPLE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Network: x → [Linear] → [ReLU] → [Linear] → [Sigmoid] → ŷ    │   │
│  │                                                                  │   │
│  │  Forward:                                                       │   │
│  │    z₁ = w₁x + b₁                                               │   │
│  │    a₁ = ReLU(z₁)                                               │   │
│  │    z₂ = w₂a₁ + b₂                                              │   │
│  │    ŷ = sigmoid(z₂)                                             │   │
│  │    L = -(y·log(ŷ) + (1-y)·log(1-ŷ))                           │   │
│  │                                                                  │   │
│  │  Backward (compute gradients):                                 │   │
│  │    ∂L/∂ŷ = -y/ŷ + (1-y)/(1-ŷ)                                 │   │
│  │    ∂L/∂z₂ = ∂L/∂ŷ × ŷ(1-ŷ)        [sigmoid derivative]       │   │
│  │    ∂L/∂w₂ = ∂L/∂z₂ × a₁            ← gradient for w₂         │   │
│  │    ∂L/∂a₁ = ∂L/∂z₂ × w₂                                       │   │
│  │    ∂L/∂z₁ = ∂L/∂a₁ × ReLU'(z₁)    [0 or 1]                   │   │
│  │    ∂L/∂w₁ = ∂L/∂z₁ × x             ← gradient for w₁         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Training Neural Networks

```
TRAINING NEURAL NETWORKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TRAINING LOOP:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  for epoch in range(num_epochs):                               │   │
│  │      for batch in data_loader:                                 │   │
│  │          1. FORWARD PASS: ŷ = model(x)                        │   │
│  │          2. COMPUTE LOSS: L = loss_fn(ŷ, y)                   │   │
│  │          3. BACKWARD PASS: compute gradients                  │   │
│  │          4. UPDATE WEIGHTS: optimizer.step()                  │   │
│  │          5. RESET GRADIENTS: optimizer.zero_grad()            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY TERMS:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  EPOCH: One complete pass through entire training data        │   │
│  │  BATCH: Subset of training data processed together            │   │
│  │  ITERATION: One weight update (one batch processed)           │   │
│  │                                                                  │   │
│  │  Example: 10,000 samples, batch_size=100                      │   │
│  │  → 100 iterations per epoch                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMIZERS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SGD (Stochastic Gradient Descent)                         │   │
│  │     w = w - η∇L                                                │   │
│  │                                                                  │   │
│  │  2. SGD with MOMENTUM                                          │   │
│  │     v = βv + η∇L                                               │   │
│  │     w = w - v                                                   │   │
│  │     (Accelerates convergence, reduces oscillation)            │   │
│  │                                                                  │   │
│  │  3. ADAM (Adaptive Moment Estimation) ★ MOST POPULAR          │   │
│  │     • Adaptive learning rate per parameter                    │   │
│  │     • Combines momentum + RMSprop                             │   │
│  │     • Default choice for most problems                        │   │
│  │                                                                  │   │
│  │  4. RMSprop                                                    │   │
│  │     • Adaptive learning rate                                  │   │
│  │     • Good for RNNs                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEARNING CURVE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Loss ▲                                                        │   │
│  │       │ ╲                                                      │   │
│  │       │  ╲ Training loss                                      │   │
│  │       │   ╲___________                                        │   │
│  │       │     ╲_________╲_________ Validation loss             │   │
│  │       │                                                        │   │
│  │       │                   ↑                                    │   │
│  │       │               Overfitting                              │   │
│  │       │               (val loss increases)                    │   │
│  │       └─────────────────────────────────────► Epochs          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Regularization Techniques

```
REGULARIZATION TECHNIQUES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PREVENT OVERFITTING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. L1/L2 REGULARIZATION (Weight Decay)                       │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ Loss = Original Loss + λΣ|wᵢ|  (L1)   │                 │   │
│  │     │ Loss = Original Loss + λΣwᵢ²   (L2)   │                 │   │
│  │     │                                        │                 │   │
│  │     │ Penalizes large weights               │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. DROPOUT ★ VERY COMMON                                      │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │  WITHOUT DROPOUT     WITH DROPOUT     │                 │   │
│  │     │  ○ ○ ○ ○             ○ ╳ ○ ╳          │                 │   │
│  │     │   ╲│╱│               ╲╲╱             │                 │   │
│  │     │  ○ ○ ○ ○             ╳ ○ ○ ╳          │                 │   │
│  │     │                                        │                 │   │
│  │     │   100%               50% dropout      │                 │   │
│  │     │                 (random neurons off)  │                 │   │
│  │     │                                        │                 │   │
│  │     │ • Randomly "turn off" neurons (p=0.2-0.5)              │   │
│  │     │ • Forces network to not rely on any single neuron    │   │
│  │     │ • Like ensemble of smaller networks                   │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. EARLY STOPPING                                             │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │                                        │                 │   │
│  │     │ Loss ▲                                │                 │   │
│  │     │      │╲   Validation                  │                 │   │
│  │     │      │ ╲_____╱                        │                 │   │
│  │     │      │       ↑ STOP HERE!             │                 │   │
│  │     │      │╲______╲ Training               │                 │   │
│  │     │      └─────────────────► Epochs       │                 │   │
│  │     │                                        │                 │   │
│  │     │ Stop training when validation loss starts increasing  │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  4. BATCH NORMALIZATION                                        │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ • Normalize activations between layers│                 │   │
│  │     │ • Reduces internal covariate shift    │                 │   │
│  │     │ • Allows higher learning rates        │                 │   │
│  │     │ • Has regularization effect           │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  5. DATA AUGMENTATION                                          │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ Create variations of training data:   │                 │   │
│  │     │ • Images: rotate, flip, crop, zoom    │                 │   │
│  │     │ • Text: synonym replacement, shuffle  │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Building Neural Network with Python

```
BUILDING NEURAL NETWORK WITH PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  USING KERAS/TENSORFLOW:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import tensorflow as tf                                        │   │
│  │  from tensorflow import keras                                   │   │
│  │  from tensorflow.keras import layers                            │   │
│  │                                                                  │   │
│  │  # Build model                                                  │   │
│  │  model = keras.Sequential([                                     │   │
│  │      layers.Dense(64, activation='relu', input_shape=(10,)),   │   │
│  │      layers.Dropout(0.2),                                       │   │
│  │      layers.Dense(32, activation='relu'),                       │   │
│  │      layers.Dropout(0.2),                                       │   │
│  │      layers.Dense(1, activation='sigmoid')  # Binary output   │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  # Compile                                                      │   │
│  │  model.compile(                                                 │   │
│  │      optimizer='adam',                                          │   │
│  │      loss='binary_crossentropy',                               │   │
│  │      metrics=['accuracy']                                       │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Train                                                        │   │
│  │  history = model.fit(                                           │   │
│  │      X_train, y_train,                                         │   │
│  │      epochs=50,                                                 │   │
│  │      batch_size=32,                                             │   │
│  │      validation_split=0.2,                                     │   │
│  │      callbacks=[                                                │   │
│  │          keras.callbacks.EarlyStopping(patience=5)            │   │
│  │      ]                                                          │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  loss, accuracy = model.evaluate(X_test, y_test)               │   │
│  │  print(f"Test accuracy: {accuracy:.4f}")                       │   │
│  │                                                                  │   │
│  │  # Predict                                                      │   │
│  │  predictions = model.predict(X_new)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USING PYTORCH:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import torch                                                   │   │
│  │  import torch.nn as nn                                         │   │
│  │  import torch.optim as optim                                   │   │
│  │                                                                  │   │
│  │  class NeuralNet(nn.Module):                                   │   │
│  │      def __init__(self, input_size):                          │   │
│  │          super().__init__()                                    │   │
│  │          self.fc1 = nn.Linear(input_size, 64)                 │   │
│  │          self.fc2 = nn.Linear(64, 32)                         │   │
│  │          self.fc3 = nn.Linear(32, 1)                          │   │
│  │          self.relu = nn.ReLU()                                │   │
│  │          self.dropout = nn.Dropout(0.2)                       │   │
│  │          self.sigmoid = nn.Sigmoid()                          │   │
│  │                                                                  │   │
│  │      def forward(self, x):                                    │   │
│  │          x = self.dropout(self.relu(self.fc1(x)))            │   │
│  │          x = self.dropout(self.relu(self.fc2(x)))            │   │
│  │          x = self.sigmoid(self.fc3(x))                       │   │
│  │          return x                                              │   │
│  │                                                                  │   │
│  │  # Initialize                                                   │   │
│  │  model = NeuralNet(input_size=10)                             │   │
│  │  criterion = nn.BCELoss()                                      │   │
│  │  optimizer = optim.Adam(model.parameters(), lr=0.001)         │   │
│  │                                                                  │   │
│  │  # Training loop                                               │   │
│  │  for epoch in range(50):                                       │   │
│  │      for batch_x, batch_y in dataloader:                      │   │
│  │          optimizer.zero_grad()                                 │   │
│  │          outputs = model(batch_x)                              │   │
│  │          loss = criterion(outputs, batch_y)                   │   │
│  │          loss.backward()                                       │   │
│  │          optimizer.step()                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NEURAL NETWORK:                                                        │
│  • Inspired by biological neurons                                     │
│  • Layers of interconnected nodes                                     │
│  • Universal function approximators                                   │
│                                                                         │
│  PERCEPTRON:                                                            │
│  • Single neuron: z = wx + b, output = step(z)                       │
│  • Only learns linear decision boundaries                             │
│  • XOR problem → need multiple layers                                 │
│                                                                         │
│  MLP (Multilayer Perceptron):                                           │
│  • Input → Hidden layers → Output                                     │
│  • Non-linear with activation functions                              │
│                                                                         │
│  ACTIVATION FUNCTIONS:                                                  │
│  • ReLU: max(0, z) - default for hidden layers                       │
│  • Sigmoid: 1/(1+e^-z) - binary output                               │
│  • Softmax: multi-class output probabilities                         │
│                                                                         │
│  TRAINING:                                                              │
│  • Forward pass: compute predictions                                 │
│  • Loss function: measure error (MSE, Cross-entropy)                 │
│  • Backpropagation: compute gradients via chain rule                 │
│  • Gradient descent: update weights to minimize loss                 │
│                                                                         │
│  REGULARIZATION:                                                        │
│  • Dropout, L2 regularization, Early stopping                        │
│  • Batch normalization, Data augmentation                            │
│                                                                         │
│  FRAMEWORKS:                                                            │
│  • TensorFlow/Keras: High-level, production-ready                    │
│  • PyTorch: Flexible, research-oriented                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan inspirasi biological dari neural network!

2. Mengapa perceptron tidak bisa menyelesaikan masalah XOR?

3. Apa fungsi activation function dalam neural network?

4. Sebutkan 3 activation function dan kapan menggunakannya!

5. Jelaskan cara kerja backpropagation!

6. Apa perbedaan Batch, Stochastic, dan Mini-batch Gradient Descent?

7. Sebutkan 3 teknik regularization untuk neural network!

8. Buatlah kode neural network sederhana dengan Keras!
```

---

## 13. Referensi

1. Goodfellow, I. - Deep Learning
2. Nielsen, M. - Neural Networks and Deep Learning
3. Géron, A. - Hands-On Machine Learning

---

## 14. Topik Selanjutnya

**Deep Learning**
- Convolutional Neural Networks (CNN)
- Recurrent Neural Networks (RNN)
- Transformer Architecture
- Transfer Learning
