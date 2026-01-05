# Deep Learning
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate-Advanced
**Keywords:** deep learning, cnn, rnn, lstm, transformer, transfer learning, gpu

---

## 1. Pendahuluan

```
DEEP LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DEEP LEARNING?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A subset of machine learning using DEEP NEURAL NETWORKS      │   │
│  │   with MULTIPLE HIDDEN LAYERS to learn hierarchical            │   │
│  │   representations of data"                                     │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │      ┌────────────────────────────────────────┐           ││   │
│  │  │      │          ARTIFICIAL INTELLIGENCE       │           ││   │
│  │  │      │     ┌────────────────────────────┐    │           ││   │
│  │  │      │     │     MACHINE LEARNING       │    │           ││   │
│  │  │      │     │   ┌──────────────────┐    │    │           ││   │
│  │  │      │     │   │  DEEP LEARNING   │    │    │           ││   │
│  │  │      │     │   │                  │    │    │           ││   │
│  │  │      │     │   │  Neural Networks │    │    │           ││   │
│  │  │      │     │   │  with many layers│    │    │           ││   │
│  │  │      │     │   └──────────────────┘    │    │           ││   │
│  │  │      │     └────────────────────────────┘    │           ││   │
│  │  │      └────────────────────────────────────────┘           ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHY "DEEP"?                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SHALLOW NETWORK            DEEP NETWORK                        │   │
│  │  (1-2 hidden layers)        (many hidden layers)               │   │
│  │                                                                  │   │
│  │  Input → Hidden → Output    Input → H1 → H2 → H3 → ... → Output│   │
│  │                                                                  │   │
│  │  Limited representation     Hierarchical representation        │   │
│  │                             (simple → complex features)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami arsitektur CNN untuk data visual                          │
│  • Mengenal RNN dan LSTM untuk data sekuensial                        │
│  • Memahami Transformer dan attention mechanism                       │
│  • Menguasai transfer learning dan pretrained models                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Deep Learning Revolution

```
DEEP LEARNING REVOLUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY ENABLERS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BIG DATA                                                    │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ • Internet generated massive datasets  │                 │   │
│  │     │ • ImageNet: 14 million labeled images  │                 │   │
│  │     │ • Deep learning thrives on data        │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. GPU COMPUTING                                               │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ • GPUs: Parallel matrix operations     │                 │   │
│  │     │ • 100x faster than CPU for training    │                 │   │
│  │     │ • NVIDIA CUDA, cuDNN                   │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. ALGORITHMIC ADVANCES                                        │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ • ReLU: Solved vanishing gradient      │                 │   │
│  │     │ • Dropout: Regularization for deep nets│                 │   │
│  │     │ • Batch Normalization: Stable training │                 │   │
│  │     │ • Adam optimizer: Adaptive learning    │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BREAKTHROUGH MOMENTS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  2012: AlexNet wins ImageNet (CNN revolution)                  │   │
│  │  2014: GANs invented (generative models)                       │   │
│  │  2015: ResNet (152 layers!)                                    │   │
│  │  2016: AlphaGo beats world champion                            │   │
│  │  2017: Transformer ("Attention Is All You Need")              │   │
│  │  2018: BERT (NLP breakthrough)                                 │   │
│  │  2020: GPT-3 (175 billion parameters)                          │   │
│  │  2022: ChatGPT (conversational AI)                             │   │
│  │  2023: GPT-4, Gemini (multimodal AI)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Convolutional Neural Networks (CNN)

```
CONVOLUTIONAL NEURAL NETWORKS (CNN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS CNN?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Neural networks designed for SPATIAL DATA (images)          │   │
│  │   using CONVOLUTION operations to extract features"           │   │
│  │                                                                  │   │
│  │  Best for: Image classification, Object detection, Segmentation│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CNN ARCHITECTURE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   INPUT    CONV     POOL     CONV     POOL    FLATTEN   FC    │   │
│  │  ┌─────┐  ┌─────┐  ┌───┐   ┌─────┐  ┌───┐   ┌─────┐  ┌────┐  │   │
│  │  │IMAGE│→ │FEAT.│→ │   │→  │FEAT.│→ │   │→  │     │→ │CAT │  │   │
│  │  │     │  │MAPS │  │   │   │MAPS │  │   │   │     │  │DOG │  │   │
│  │  │ 🐱  │  │     │  │   │   │     │  │   │   │     │  │... │  │   │
│  │  └─────┘  └─────┘  └───┘   └─────┘  └───┘   └─────┘  └────┘  │   │
│  │  224×224   222×222  111×111  109×109  54×54   Vector   Classes│   │
│  │  ×3        ×32      ×32      ×64      ×64               │   │
│  │                                                                  │   │
│  │  ◄─── Feature Extraction ───►◄─── Classification ───►         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONVOLUTION OPERATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   INPUT IMAGE         KERNEL/FILTER        OUTPUT (Feature Map)│   │
│  │   ┌───┬───┬───┬───┐   ┌───┬───┬───┐      ┌───┬───┐             │   │
│  │   │ 1 │ 2 │ 3 │ 0 │   │ 1 │ 0 │-1 │      │ 4 │ 2 │             │   │
│  │   ├───┼───┼───┼───┤ * │ 1 │ 0 │-1 │  =   ├───┼───┤             │   │
│  │   │ 4 │ 5 │ 6 │ 1 │   │ 1 │ 0 │-1 │      │ 7 │ 3 │             │   │
│  │   ├───┼───┼───┼───┤   └───┴───┴───┘      └───┴───┘             │   │
│  │   │ 7 │ 8 │ 9 │ 2 │      3×3 filter                            │   │
│  │   ├───┼───┼───┼───┤                                            │   │
│  │   │ 0 │ 1 │ 2 │ 3 │   Filter slides across image              │   │
│  │   └───┴───┴───┴───┘   detecting specific patterns             │   │
│  │        4×4                                                      │   │
│  │                                                                  │   │
│  │   Calculation:                                                  │   │
│  │   (1×1)+(2×0)+(3×-1)+(4×1)+(5×0)+(6×-1)+(7×1)+(8×0)+(9×-1)    │   │
│  │   = 1 + 0 - 3 + 4 + 0 - 6 + 7 + 0 - 9 = -6                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POOLING LAYER:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MAX POOLING (2×2):                                             │   │
│  │  ┌───┬───┬───┬───┐       ┌───┬───┐                             │   │
│  │  │ 1 │ 3 │ 2 │ 4 │       │ 5 │ 6 │                             │   │
│  │  ├───┼───┼───┼───┤  →    ├───┼───┤                             │   │
│  │  │ 5 │ 2 │ 6 │ 1 │       │ 8 │ 9 │                             │   │
│  │  ├───┼───┼───┼───┤       └───┴───┘                             │   │
│  │  │ 7 │ 8 │ 1 │ 2 │                                             │   │
│  │  ├───┼───┼───┼───┤   Takes MAX value from each 2×2 region     │   │
│  │  │ 3 │ 4 │ 9 │ 5 │   → Reduces dimensionality                 │   │
│  │  └───┴───┴───┴───┘   → Translation invariance                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. CNN Feature Learning

```
CNN FEATURE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HIERARCHICAL FEATURE LEARNING:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Layer 1         Layer 2         Layer 3         Layer 4       │   │
│  │  (Edges)         (Textures)      (Parts)         (Objects)     │   │
│  │                                                                  │   │
│  │  ┌─────┐         ┌─────┐         ┌─────┐         ┌─────┐       │   │
│  │  │ ─── │         │░░░░░│         │  👁  │        │  🐱 │       │   │
│  │  │ │   │   →     │▓▓▓▓▓│   →     │  👃  │   →    │      │      │   │
│  │  │ ╱   │         │░▓░▓░│         │  👄  │        │ Cat! │      │   │
│  │  └─────┘         └─────┘         └─────┘         └─────┘       │   │
│  │                                                                  │   │
│  │  Simple          Combinations    Complex          Full          │   │
│  │  patterns        of edges        parts            objects       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHY CNN IS BETTER FOR IMAGES?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PARAMETER SHARING                                           │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ Same filter applied across entire image│                 │   │
│  │     │ MLP: 224×224×3 = 150,528 inputs       │                 │   │
│  │     │ CNN: 3×3×3 = 27 parameters per filter │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  2. LOCAL CONNECTIVITY                                          │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ Each neuron looks at small local region│                 │   │
│  │     │ Captures spatial relationships         │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  │  3. TRANSLATION INVARIANCE                                      │   │
│  │     ┌────────────────────────────────────────┐                 │   │
│  │     │ Cat in corner = Cat in center         │                 │   │
│  │     │ Pooling helps achieve this            │                 │   │
│  │     └────────────────────────────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FAMOUS CNN ARCHITECTURES:                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Name      │ Year │ Depth  │ Key Innovation                   │    │
│  │────────────┼──────┼────────┼──────────────────────────────────│    │
│  │  LeNet-5   │ 1998 │ 5      │ Original CNN architecture        │    │
│  │  AlexNet   │ 2012 │ 8      │ ReLU, Dropout, GPU training      │    │
│  │  VGGNet    │ 2014 │ 16-19  │ Small 3×3 filters, deeper        │    │
│  │  GoogLeNet │ 2014 │ 22     │ Inception modules                │    │
│  │  ResNet    │ 2015 │ 152    │ Skip connections, very deep      │    │
│  │  EfficientNet│2019│ ~     │ Compound scaling                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Recurrent Neural Networks (RNN)

```
RECURRENT NEURAL NETWORKS (RNN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS RNN?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Neural networks designed for SEQUENTIAL DATA where           │   │
│  │   current output depends on previous computations"             │   │
│  │                                                                  │   │
│  │  Best for: Text, Time series, Speech, Video                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RNN vs FEEDFORWARD:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FEEDFORWARD (no memory):                                      │   │
│  │     x → [Network] → y                                           │   │
│  │     Each input processed independently                         │   │
│  │                                                                  │   │
│  │  RNN (has memory):                                              │   │
│  │     x₁ → [Network] → y₁                                         │   │
│  │              ↓ hₜ (hidden state)                                │   │
│  │     x₂ → [Network] → y₂                                         │   │
│  │              ↓ hₜ                                               │   │
│  │     x₃ → [Network] → y₃                                         │   │
│  │                                                                  │   │
│  │     Previous outputs influence current output                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RNN ARCHITECTURE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FOLDED VIEW:              UNFOLDED VIEW:                      │   │
│  │                                                                  │   │
│  │     ┌───────┐              ┌───┐   ┌───┐   ┌───┐   ┌───┐      │   │
│  │     │   A   │──────►       │ A │──►│ A │──►│ A │──►│ A │      │   │
│  │     └───┬───┘              └─┬─┘   └─┬─┘   └─┬─┘   └─┬─┘      │   │
│  │    ↑    │                    │       │       │       │        │   │
│  │   hₜ   ▼                     ▼       ▼       ▼       ▼        │   │
│  │     [x] [y]                 h₀→h₁   h₁→h₂   h₂→h₃   h₃→h₄    │   │
│  │                             x₁ y₁   x₂ y₂   x₃ y₃   x₄ y₄    │   │
│  │                                                                  │   │
│  │  Equation:                                                      │   │
│  │  hₜ = f(Wₕhₜ₋₁ + Wₓxₜ + b)                                     │   │
│  │  yₜ = g(Wᵧhₜ + c)                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RNN APPLICATIONS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MANY-TO-ONE (Sentiment Analysis)                           │   │
│  │     "I love this movie" → [RNN] → Positive ⭐                  │   │
│  │                                                                  │   │
│  │  2. ONE-TO-MANY (Text Generation)                              │   │
│  │     "Start" → [RNN] → The cat sat on the mat                  │   │
│  │                                                                  │   │
│  │  3. MANY-TO-MANY (Translation)                                 │   │
│  │     "Hello world" → [RNN] → "Halo dunia"                      │   │
│  │                                                                  │   │
│  │  4. MANY-TO-MANY (Same length - POS Tagging)                  │   │
│  │     "The cat sat" → [RNN] → DET NOUN VERB                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROBLEM: VANISHING GRADIENT                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  For long sequences, gradients shrink exponentially            │   │
│  │  → Cannot learn long-term dependencies                         │   │
│  │                                                                  │   │
│  │  "The cat, which ate the fish that was in the bowl, was ___"  │   │
│  │          ↑                                                  ↑   │   │
│  │       (far apart - RNN forgets!)                               │   │
│  │                                                                  │   │
│  │  Solution: LSTM and GRU                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. LSTM and GRU

```
LSTM AND GRU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LSTM (Long Short-Term Memory):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "RNN architecture with GATES to control information flow"     │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                                                         │   │   │
│  │  │           Cell State (Cₜ) - "Memory Highway"           │   │   │
│  │  │        ─────────────────────────────────────────►       │   │   │
│  │  │              ×              +              ×            │   │   │
│  │  │              ↑              ↑              ↑            │   │   │
│  │  │         ┌────┴────┐   ┌────┴────┐   ┌────┴────┐       │   │   │
│  │  │         │ Forget  │   │ Input   │   │ Output  │       │   │   │
│  │  │         │  Gate   │   │  Gate   │   │  Gate   │       │   │   │
│  │  │         └────┬────┘   └────┬────┘   └────┬────┘       │   │   │
│  │  │              │              │              │            │   │   │
│  │  │         [hₜ₋₁, xₜ]    [hₜ₋₁, xₜ]    [hₜ₋₁, xₜ]       │   │   │
│  │  │                                                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  THREE GATES:                                                   │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  1. FORGET GATE: What to remove from memory               ││   │
│  │  │     fₜ = σ(Wf · [hₜ₋₁, xₜ] + bf)                          ││   │
│  │  │     Output: 0 (forget) to 1 (keep)                        ││   │
│  │  │                                                            ││   │
│  │  │  2. INPUT GATE: What new info to add                      ││   │
│  │  │     iₜ = σ(Wi · [hₜ₋₁, xₜ] + bi)                          ││   │
│  │  │     C̃ₜ = tanh(Wc · [hₜ₋₁, xₜ] + bc)                       ││   │
│  │  │                                                            ││   │
│  │  │  3. OUTPUT GATE: What to output                           ││   │
│  │  │     oₜ = σ(Wo · [hₜ₋₁, xₜ] + bo)                          ││   │
│  │  │     hₜ = oₜ * tanh(Cₜ)                                     ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GRU (Gated Recurrent Unit):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Simplified LSTM with FEWER GATES (2 instead of 3)"          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  1. RESET GATE: How much past to forget                   ││   │
│  │  │     rₜ = σ(Wr · [hₜ₋₁, xₜ])                               ││   │
│  │  │                                                            ││   │
│  │  │  2. UPDATE GATE: Balance between old and new              ││   │
│  │  │     zₜ = σ(Wz · [hₜ₋₁, xₜ])                               ││   │
│  │  │                                                            ││   │
│  │  │  Output:                                                   ││   │
│  │  │     h̃ₜ = tanh(W · [rₜ * hₜ₋₁, xₜ])                        ││   │
│  │  │     hₜ = (1 - zₜ) * hₜ₋₁ + zₜ * h̃ₜ                        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  LSTM vs GRU:                                                   │   │
│  │  • GRU: Fewer parameters, faster training                     │   │
│  │  • LSTM: More expressive, better for very long sequences     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Transformer Architecture

```
TRANSFORMER ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REVOLUTION: "Attention Is All You Need" (2017)                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Uses ATTENTION mechanism instead of recurrence"              │   │
│  │                                                                  │   │
│  │  RNN: Sequential processing (slow)                             │   │
│  │  Transformer: Parallel processing (fast, scalable)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELF-ATTENTION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "The cat sat on the mat because it was tired"                 │   │
│  │                                                                  │   │
│  │  What does "it" refer to?                                      │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  The  cat  sat  on  the  mat  because  it  was  tired  │   │   │
│  │  │   ↑    ▲                            │                   │   │   │
│  │  │   │    └────────────────────────────┘                   │   │   │
│  │  │   │         HIGH ATTENTION                               │   │   │
│  │  │   │                                                      │   │   │
│  │  │   └── LOW ATTENTION                                      │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  Self-attention computes RELEVANCE score between all pairs    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATTENTION MECHANISM (Query, Key, Value):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Attention(Q, K, V) = softmax(QK^T / √dₖ) · V                  │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Each word generates:                                      ││   │
│  │  │  • Query (Q): "What am I looking for?"                    ││   │
│  │  │  • Key (K): "What do I contain?"                          ││   │
│  │  │  • Value (V): "What info do I provide?"                   ││   │
│  │  │                                                            ││   │
│  │  │      Q · K^T  →  Attention Score  →  Weighted V           ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRANSFORMER ARCHITECTURE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ENCODER                    DECODER                     │   │
│  │     ┌──────────────┐          ┌──────────────┐                │   │
│  │     │    Output    │          │    Output    │                │   │
│  │     │      ↑       │          │      ↑       │                │   │
│  │     │ Feed Forward │          │ Feed Forward │                │   │
│  │     │      ↑       │          │      ↑       │                │   │
│  │  ×N │ Add & Norm   │       ×N │ Add & Norm   │                │   │
│  │     │      ↑       │          │      ↑       │                │   │
│  │     │Multi-Head    │◄─────────│Cross Attention│               │   │
│  │     │ Self-Attn    │          │      ↑       │                │   │
│  │     │      ↑       │          │ Add & Norm   │                │   │
│  │     │ Add & Norm   │          │      ↑       │                │   │
│  │     │      ↑       │          │Masked Self-Attn│              │   │
│  │     │   Input +    │          │      ↑       │                │   │
│  │     │   Pos Embed  │          │   Output +   │                │   │
│  │     └──────────────┘          │   Pos Embed  │                │   │
│  │           ↑                   └──────────────┘                │   │
│  │      Input Text                     ↑                         │   │
│  │                              Previous Output                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRANSFORMER-BASED MODELS:                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Model    │ Type          │ Use Case                          │    │
│  │───────────┼───────────────┼────────────────────────────────────│    │
│  │  BERT     │ Encoder-only  │ Classification, NER, QA           │    │
│  │  GPT      │ Decoder-only  │ Text generation                   │    │
│  │  T5       │ Encoder-Decoder│ Translation, Summarization       │    │
│  │  ViT      │ Encoder       │ Image classification              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Transfer Learning

```
TRANSFER LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS TRANSFER LEARNING?                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Using knowledge learned from one task to improve             │   │
│  │   performance on a DIFFERENT but RELATED task"                 │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │   PRETRAINED MODEL           YOUR TASK                    ││   │
│  │  │   (trained on millions)       (small dataset)             ││   │
│  │  │                                                            ││   │
│  │  │   ┌─────────────┐            ┌─────────────┐              ││   │
│  │  │   │  ImageNet   │  ──────►   │  Your cats  │              ││   │
│  │  │   │  (1M images)│  Transfer  │  vs dogs    │              ││   │
│  │  │   │  1000 classes│           │  (100 images)│             ││   │
│  │  │   └─────────────┘            └─────────────┘              ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHY TRANSFER LEARNING?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Little data needed (100s vs millions)                      │   │
│  │  • Faster training (hours vs weeks)                           │   │
│  │  • Better performance (pretrained features)                   │   │
│  │  • Less compute (no need for expensive GPUs)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TWO APPROACHES:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FEATURE EXTRACTION (Freeze base)                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │   ┌─────────────────────┐    ┌───────────┐            │ │   │
│  │     │   │ Pretrained Model    │    │ New Head  │            │ │   │
│  │     │   │ (FROZEN - no update)│ ─► │(trainable)│ ─► Output  │ │   │
│  │     │   │ [Edge][Texture][Part]│    │ [FC] [Out]│            │ │   │
│  │     │   └─────────────────────┘    └───────────┘            │ │   │
│  │     │                                                        │ │   │
│  │     │   Use when: Very small dataset, similar task          │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. FINE-TUNING (Unfreeze some/all)                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │   ┌─────────────────────┐    ┌───────────┐            │ │   │
│  │     │   │ Pretrained Model    │    │ New Head  │            │ │   │
│  │     │   │ (partially trainable)─► │(trainable)│ ─► Output  │ │   │
│  │     │   │ [FROZEN][Train][Train]   │ [FC] [Out]│            │ │   │
│  │     │   └─────────────────────┘    └───────────┘            │ │   │
│  │     │                                                        │ │   │
│  │     │   Use when: More data available, different domain     │ │   │
│  │     │   Tip: Use lower learning rate for base              │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POPULAR PRETRAINED MODELS:                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Domain     │ Models                                          │    │
│  │─────────────┼─────────────────────────────────────────────────│    │
│  │  Vision     │ ResNet, VGG, EfficientNet, ViT                 │    │
│  │  NLP        │ BERT, RoBERTa, GPT, T5                         │    │
│  │  Multimodal │ CLIP, DALL-E, Flamingo                         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Deep Learning with Keras

```
DEEP LEARNING WITH KERAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CNN FOR IMAGE CLASSIFICATION:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import tensorflow as tf                                        │   │
│  │  from tensorflow.keras import layers, models                   │   │
│  │                                                                  │   │
│  │  # Build CNN                                                    │   │
│  │  model = models.Sequential([                                    │   │
│  │      # Convolutional layers                                    │   │
│  │      layers.Conv2D(32, (3,3), activation='relu',              │   │
│  │                    input_shape=(224, 224, 3)),                 │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │      layers.Conv2D(64, (3,3), activation='relu'),             │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │      layers.Conv2D(128, (3,3), activation='relu'),            │   │
│  │      layers.MaxPooling2D((2, 2)),                             │   │
│  │                                                                  │   │
│  │      # Dense layers                                            │   │
│  │      layers.Flatten(),                                         │   │
│  │      layers.Dense(512, activation='relu'),                    │   │
│  │      layers.Dropout(0.5),                                      │   │
│  │      layers.Dense(10, activation='softmax')  # 10 classes    │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  model.compile(optimizer='adam',                               │   │
│  │                loss='categorical_crossentropy',               │   │
│  │                metrics=['accuracy'])                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRANSFER LEARNING WITH PRETRAINED MODEL:                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from tensorflow.keras.applications import ResNet50           │   │
│  │                                                                  │   │
│  │  # Load pretrained model (without top layer)                  │   │
│  │  base_model = ResNet50(weights='imagenet',                    │   │
│  │                         include_top=False,                     │   │
│  │                         input_shape=(224, 224, 3))             │   │
│  │                                                                  │   │
│  │  # Freeze base model                                           │   │
│  │  base_model.trainable = False                                  │   │
│  │                                                                  │   │
│  │  # Add custom head                                              │   │
│  │  model = models.Sequential([                                    │   │
│  │      base_model,                                                │   │
│  │      layers.GlobalAveragePooling2D(),                         │   │
│  │      layers.Dense(256, activation='relu'),                    │   │
│  │      layers.Dropout(0.5),                                      │   │
│  │      layers.Dense(2, activation='softmax')  # Binary          │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  # Fine-tuning (optional)                                      │   │
│  │  base_model.trainable = True                                   │   │
│  │  for layer in base_model.layers[:-20]:                        │   │
│  │      layer.trainable = False  # Freeze first layers          │   │
│  │                                                                  │   │
│  │  model.compile(optimizer=tf.keras.optimizers.Adam(1e-5),      │   │
│  │                loss='categorical_crossentropy',               │   │
│  │                metrics=['accuracy'])                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LSTM FOR SEQUENCE DATA:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  model = models.Sequential([                                    │   │
│  │      layers.Embedding(vocab_size, 128,                        │   │
│  │                       input_length=max_len),                   │   │
│  │      layers.LSTM(64, return_sequences=True),                  │   │
│  │      layers.LSTM(32),                                          │   │
│  │      layers.Dense(64, activation='relu'),                     │   │
│  │      layers.Dropout(0.5),                                      │   │
│  │      layers.Dense(1, activation='sigmoid')                    │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  model.compile(optimizer='adam',                               │   │
│  │                loss='binary_crossentropy',                    │   │
│  │                metrics=['accuracy'])                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Hugging Face Transformers

```
HUGGING FACE TRANSFORMERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HUGGING FACE ECOSYSTEM:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  🤗 Hub: Repository of pretrained models                       │   │
│  │  📦 Transformers: Easy-to-use library                          │   │
│  │  📊 Datasets: Ready-to-use datasets                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  QUICK START - SENTIMENT ANALYSIS:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import pipeline                              │   │
│  │                                                                  │   │
│  │  # Load pretrained pipeline                                    │   │
│  │  classifier = pipeline("sentiment-analysis")                  │   │
│  │                                                                  │   │
│  │  # Make predictions                                            │   │
│  │  result = classifier("I love this movie!")                    │   │
│  │  # [{'label': 'POSITIVE', 'score': 0.9998}]                   │   │
│  │                                                                  │   │
│  │  # Multiple texts                                              │   │
│  │  results = classifier([                                        │   │
│  │      "Great product!",                                        │   │
│  │      "Worst experience ever.",                                │   │
│  │      "It's okay, nothing special."                           │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OTHER PIPELINES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Text generation                                             │   │
│  │  generator = pipeline("text-generation", model="gpt2")        │   │
│  │  text = generator("Once upon a time", max_length=50)          │   │
│  │                                                                  │   │
│  │  # Named Entity Recognition                                    │   │
│  │  ner = pipeline("ner")                                         │   │
│  │  entities = ner("Apple is located in Cupertino")              │   │
│  │                                                                  │   │
│  │  # Question Answering                                          │   │
│  │  qa = pipeline("question-answering")                          │   │
│  │  answer = qa(question="What is AI?",                          │   │
│  │              context="AI is artificial intelligence...")      │   │
│  │                                                                  │   │
│  │  # Translation                                                  │   │
│  │  translator = pipeline("translation_en_to_fr")                │   │
│  │  result = translator("Hello, how are you?")                   │   │
│  │                                                                  │   │
│  │  # Summarization                                               │   │
│  │  summarizer = pipeline("summarization")                       │   │
│  │  summary = summarizer(long_article, max_length=130)           │   │
│  │                                                                  │   │
│  │  # Zero-shot classification                                   │   │
│  │  classifier = pipeline("zero-shot-classification")            │   │
│  │  result = classifier("This is about cooking",                 │   │
│  │                       candidate_labels=["food", "tech", "sport"])│ │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FINE-TUNING BERT:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import BertTokenizer, BertForSequenceClassification│
│  │  from transformers import Trainer, TrainingArguments          │   │
│  │                                                                  │   │
│  │  # Load tokenizer and model                                    │   │
│  │  tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')│   │
│  │  model = BertForSequenceClassification.from_pretrained(       │   │
│  │      'bert-base-uncased', num_labels=2                        │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Tokenize data                                               │   │
│  │  def tokenize(examples):                                       │   │
│  │      return tokenizer(examples['text'], padding='max_length', │   │
│  │                        truncation=True)                        │   │
│  │                                                                  │   │
│  │  tokenized_data = dataset.map(tokenize, batched=True)         │   │
│  │                                                                  │   │
│  │  # Training arguments                                          │   │
│  │  training_args = TrainingArguments(                           │   │
│  │      output_dir='./results',                                  │   │
│  │      num_train_epochs=3,                                       │   │
│  │      per_device_train_batch_size=16,                          │   │
│  │      evaluation_strategy='epoch'                               │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Train                                                        │   │
│  │  trainer = Trainer(model=model, args=training_args,           │   │
│  │                    train_dataset=train_data,                   │   │
│  │                    eval_dataset=val_data)                      │   │
│  │  trainer.train()                                               │   │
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
│  DEEP LEARNING:                                                         │
│  • Neural networks with many hidden layers                            │
│  • Learns hierarchical features automatically                        │
│  • Enabled by big data, GPUs, and algorithmic advances              │
│                                                                         │
│  CNN (Convolutional Neural Networks):                                  │
│  • Designed for spatial data (images)                                │
│  • Convolution: extract local features                               │
│  • Pooling: reduce dimensionality, translation invariance            │
│  • Architectures: AlexNet, VGG, ResNet, EfficientNet                 │
│                                                                         │
│  RNN (Recurrent Neural Networks):                                      │
│  • Designed for sequential data (text, time series)                  │
│  • Has memory (hidden state)                                         │
│  • Problem: Vanishing gradient                                       │
│  • Solution: LSTM, GRU (gated mechanisms)                            │
│                                                                         │
│  TRANSFORMER:                                                           │
│  • Attention mechanism (Query, Key, Value)                           │
│  • Parallel processing (faster than RNN)                             │
│  • Models: BERT (encoder), GPT (decoder), T5 (both)                  │
│                                                                         │
│  TRANSFER LEARNING:                                                     │
│  • Reuse pretrained models                                           │
│  • Feature extraction or Fine-tuning                                 │
│  • Less data, faster training, better results                        │
│                                                                         │
│  TOOLS:                                                                 │
│  • TensorFlow/Keras: Production-ready                                │
│  • PyTorch: Research-oriented                                        │
│  • Hugging Face: Pretrained transformers                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Apa perbedaan Deep Learning dan Machine Learning biasa?

2. Jelaskan cara kerja Convolution pada CNN!

3. Apa fungsi Pooling Layer dalam CNN?

4. Mengapa RNN memiliki masalah vanishing gradient?

5. Bagaimana LSTM mengatasi masalah vanishing gradient?

6. Jelaskan konsep Self-Attention pada Transformer!

7. Apa perbedaan Feature Extraction dan Fine-tuning?

8. Implementasikan transfer learning menggunakan Keras!
```

---

## 13. Referensi

1. Goodfellow, I. - Deep Learning
2. Chollet, F. - Deep Learning with Python
3. Vaswani, A. - Attention Is All You Need

---

## 14. Topik Selanjutnya

**Natural Language Processing**
- Text Preprocessing
- Word Embeddings (Word2Vec, GloVe)
- Sentiment Analysis
- Text Classification
