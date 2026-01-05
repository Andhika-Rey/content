# Etika dalam Data Science
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** data ethics, privacy, bias, fairness, GDPR, responsible AI, data governance

---

## 1. Pentingnya Etika Data Science

```
WHY DATA ETHICS MATTERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "With great data comes great responsibility."                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA SCIENCE IMPACT:                                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  ● Kredit diterima atau ditolak                                  │ │
│  │  ● Penerimaan kerja atau tidak                                   │ │
│  │  ● Diagnosis medis                                                │ │
│  │  ● Keputusan hukum                                                │ │
│  │  ● Konten yang dilihat di media sosial                           │ │
│  │  ● Harga yang dibayar                                             │ │
│  │                                                                    │ │
│  │  → Keputusan AI dapat mengubah hidup seseorang!                  │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CORE ETHICAL PRINCIPLES:                                              │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │                 │  │                 │  │                 │         │
│  │    PRIVACY      │  │    FAIRNESS     │  │  TRANSPARENCY   │         │
│  │                 │  │                 │  │                 │         │
│  │  Perlindungan   │  │  Tidak bias     │  │  Dapat          │         │
│  │  data pribadi   │  │  atau diskri-   │  │  dijelaskan     │         │
│  │                 │  │  minatif        │  │  & dipahami     │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │                 │  │                 │  │                 │         │
│  │ ACCOUNTABILITY  │  │    CONSENT      │  │     SAFETY      │         │
│  │                 │  │                 │  │                 │         │
│  │  Bertanggung    │  │  Persetujuan    │  │  Tidak membaha- │         │
│  │  jawab atas     │  │  pengguna       │  │  yakan pengguna │         │
│  │  keputusan      │  │  untuk data     │  │                 │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Privacy

```
DATA PRIVACY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERSONAL DATA = informasi yang dapat mengidentifikasi individu.      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF PERSONAL DATA:                                               │
│                                                                         │
│  DIRECT IDENTIFIERS:           INDIRECT/QUASI IDENTIFIERS:            │
│  ─────────────────────         ───────────────────────────            │
│  • Nama                        • Tanggal lahir                        │
│  • NIK/KTP                     • Kode pos                             │
│  • Email                       • Jenis kelamin                        │
│  • Nomor telepon               • Pekerjaan                            │
│  • Alamat lengkap              • Tinggi/berat badan                   │
│                                                                         │
│  SENSITIVE DATA:                                                       │
│  ─────────────────                                                     │
│  • Ras/etnis                   • Orientasi seksual                    │
│  • Agama                       • Data kesehatan                       │
│  • Pandangan politik           • Data biometrik                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA PROTECTION TECHNIQUES:                                           │
│                                                                         │
│  1. ANONYMIZATION                                                      │
│     Menghapus semua pengidentifikasi secara permanen                  │
│     Contoh: Mengganti nama dengan "Person A"                          │
│                                                                         │
│  2. PSEUDONYMIZATION                                                   │
│     Mengganti pengidentifikasi dengan pseudonym                       │
│     (dapat dikembalikan dengan key)                                   │
│     Contoh: John Doe → ID12345                                        │
│                                                                         │
│  3. DATA MASKING                                                       │
│     Menyembunyikan sebagian data                                      │
│     Contoh: 08123****789                                              │
│                                                                         │
│  4. ENCRYPTION                                                         │
│     Mengenkripsi data saat transit dan penyimpanan                    │
│                                                                         │
│  5. DIFFERENTIAL PRIVACY                                               │
│     Menambahkan noise untuk melindungi individu                       │
│     sambil mempertahankan statistik agregat                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. GDPR and Data Regulations

```
GDPR & DATA REGULATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GDPR (General Data Protection Regulation)                            │
│  ─────────────────────────────────────────                             │
│  Regulasi Eropa (2018), tapi berdampak global.                        │
│                                                                         │
│  KEY PRINCIPLES:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ 1. LAWFULNESS, FAIRNESS, TRANSPARENCY                            │ │
│  │    Data harus diproses secara sah, adil, transparan              │ │
│  │                                                                    │ │
│  │ 2. PURPOSE LIMITATION                                             │ │
│  │    Hanya untuk tujuan yang dinyatakan                            │ │
│  │                                                                    │ │
│  │ 3. DATA MINIMIZATION                                              │ │
│  │    Kumpulkan hanya yang diperlukan                               │ │
│  │                                                                    │ │
│  │ 4. ACCURACY                                                       │ │
│  │    Data harus akurat dan diperbarui                              │ │
│  │                                                                    │ │
│  │ 5. STORAGE LIMITATION                                             │ │
│  │    Jangan simpan lebih lama dari yang diperlukan                 │ │
│  │                                                                    │ │
│  │ 6. INTEGRITY & CONFIDENTIALITY                                    │ │
│  │    Keamanan data                                                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA SUBJECT RIGHTS:                                                  │
│                                                                         │
│  • RIGHT TO ACCESS      - Melihat data apa yang disimpan             │
│  • RIGHT TO RECTIFY     - Memperbaiki data yang salah                │
│  • RIGHT TO ERASURE     - "Right to be forgotten"                    │
│  • RIGHT TO PORTABILITY - Memindahkan data ke layanan lain           │
│  • RIGHT TO OBJECT      - Menolak pemrosesan data                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OTHER REGULATIONS:                                                    │
│                                                                         │
│  • CCPA (California Consumer Privacy Act) - USA                       │
│  • LGPD (Lei Geral de Proteção de Dados) - Brazil                    │
│  • PDPA (Personal Data Protection Act) - Singapore                   │
│  • UU PDP (Undang-Undang Perlindungan Data Pribadi) - Indonesia      │
│                                                                         │
│  PENALTIES:                                                            │
│  GDPR: Up to €20 million or 4% of annual global revenue!             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Bias in Machine Learning

```
BIAS IN MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "AI systems can inherit and amplify human biases."                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF BIAS:                                                        │
│                                                                         │
│  1. HISTORICAL BIAS                                                    │
│     ─────────────────                                                  │
│     Data mencerminkan ketidakadilan masa lalu.                        │
│                                                                         │
│     Contoh: Jika historis karyawan wanita lebih sedikit,             │
│     model hiring akan meniru pola tersebut.                          │
│                                                                         │
│  2. SAMPLING BIAS                                                      │
│     ──────────────                                                     │
│     Data training tidak mewakili populasi sebenarnya.                │
│                                                                         │
│     Contoh: Dataset wajah didominasi orang kulit putih →             │
│     facial recognition buruk untuk kulit gelap.                       │
│                                                                         │
│  3. MEASUREMENT BIAS                                                   │
│     ─────────────────                                                  │
│     Cara pengumpulan data berbeda antar grup.                        │
│                                                                         │
│     Contoh: Akses kesehatan berbeda → data kesehatan tidak setara.   │
│                                                                         │
│  4. ALGORITHMIC BIAS                                                   │
│     ─────────────────                                                  │
│     Algoritma sendiri menghasilkan hasil yang tidak adil.            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REAL-WORLD EXAMPLES:                                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ ❌ Amazon Hiring Tool (2018)                                      │ │
│  │    Model lebih memilih pria karena data historis                 │ │
│  │                                                                    │ │
│  │ ❌ COMPAS Recidivism Algorithm                                    │ │
│  │    Lebih salah memprediksi Black defendants sebagai high-risk    │ │
│  │                                                                    │ │
│  │ ❌ Healthcare Algorithm (2019)                                    │ │
│  │    Meremehkan kebutuhan pasien kulit hitam                       │ │
│  │                                                                    │ │
│  │ ❌ Google Photos (2015)                                           │ │
│  │    Melabeli orang kulit hitam sebagai "gorillas"                 │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Fairness in AI

```
FAIRNESS IN AI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FAIRNESS METRICS:                                                     │
│                                                                         │
│  1. DEMOGRAPHIC PARITY                                                 │
│     ─────────────────────                                              │
│     Hasil positif harus sama rate-nya di semua grup.                 │
│                                                                         │
│     P(Ŷ = 1 | A = 0) = P(Ŷ = 1 | A = 1)                              │
│                                                                         │
│     Contoh: Rate approval kredit sama untuk semua ras.               │
│                                                                         │
│  2. EQUALITY OF OPPORTUNITY                                            │
│     ─────────────────────────                                          │
│     True positive rate sama di semua grup.                           │
│                                                                         │
│     P(Ŷ = 1 | Y = 1, A = 0) = P(Ŷ = 1 | Y = 1, A = 1)                │
│                                                                         │
│  3. EQUALIZED ODDS                                                     │
│     ─────────────────                                                  │
│     TPR dan FPR sama di semua grup.                                  │
│                                                                         │
│  4. INDIVIDUAL FAIRNESS                                                │
│     ────────────────────                                               │
│     Individu serupa diperlakukan serupa.                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ⚠️ FAIRNESS TRADE-OFFS:                                              │
│     Tidak ada definisi fairness yang universal!                       │
│     Beberapa metrik dapat saling bertentangan.                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BIAS MITIGATION STRATEGIES:                                           │
│                                                                         │
│  PRE-PROCESSING:                    IN-PROCESSING:                    │
│  • Balance training data           • Fair constraints in algorithm   │
│  • Remove biased features          • Adversarial debiasing           │
│  • Reweighting samples                                                │
│                                                                         │
│  POST-PROCESSING:                   MONITORING:                        │
│  • Adjust thresholds per group     • Continuous fairness audits      │
│  • Calibrate predictions           • Track metrics over time         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Explainability & Transparency

```
EXPLAINABILITY & TRANSPARENCY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY EXPLAINABILITY MATTERS:                                           │
│                                                                         │
│  • Membangun TRUST dengan pengguna                                    │
│  • Memenuhi REGULASI (GDPR "right to explanation")                   │
│  • Debugging dan IMPROVEMENT model                                    │
│  • Deteksi BIAS dan ERROR                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERPRETABLE vs BLACK BOX:                                           │
│                                                                         │
│  INTERPRETABLE:                    BLACK BOX:                         │
│  ─────────────                     ───────────                        │
│  • Linear Regression              • Deep Neural Networks             │
│  • Decision Trees                 • Ensemble methods                 │
│  • Rule-based systems             • Complex transformations          │
│                                                                         │
│  Simple, understandable           Powerful but opaque               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXPLAINABILITY TECHNIQUES:                                            │
│                                                                         │
│  1. FEATURE IMPORTANCE                                                 │
│     ────────────────────                                               │
│     Fitur mana yang paling berpengaruh?                              │
│                                                                         │
│     from sklearn.ensemble import RandomForestClassifier              │
│     model.feature_importances_                                        │
│                                                                         │
│  2. SHAP (SHapley Additive exPlanations)                              │
│     ─────────────────────────────────────                             │
│     Kontribusi setiap fitur untuk prediksi individual.               │
│                                                                         │
│     import shap                                                        │
│     explainer = shap.Explainer(model)                                 │
│     shap_values = explainer(X)                                        │
│                                                                         │
│  3. LIME (Local Interpretable Model-agnostic Explanations)           │
│     ──────────────────────────────────────────────────                │
│     Model sederhana lokal untuk menjelaskan prediksi.                │
│                                                                         │
│     from lime import lime_tabular                                     │
│     explainer = lime_tabular.LimeTabularExplainer(X_train)           │
│                                                                         │
│  4. COUNTERFACTUAL EXPLANATIONS                                       │
│     ───────────────────────────                                       │
│     "What would need to change for a different outcome?"             │
│     "Jika income 10% lebih tinggi, kredit akan disetujui."          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Informed Consent

```
INFORMED CONSENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Consent = Persetujuan SADAR dari pengguna untuk penggunaan data.     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REQUIREMENTS FOR VALID CONSENT:                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  ✓ FREELY GIVEN                                                  │ │
│  │    Tidak ada paksaan atau konsekuensi negatif jika menolak       │ │
│  │                                                                    │ │
│  │  ✓ SPECIFIC                                                      │ │
│  │    Untuk tujuan tertentu, bukan blanket consent                  │ │
│  │                                                                    │ │
│  │  ✓ INFORMED                                                      │ │
│  │    Pengguna memahami apa yang mereka setujui                     │ │
│  │                                                                    │ │
│  │  ✓ UNAMBIGUOUS                                                   │ │
│  │    Tindakan afirmatif yang jelas (bukan default opt-in)          │ │
│  │                                                                    │ │
│  │  ✓ WITHDRAWABLE                                                  │ │
│  │    Dapat dicabut kapan saja                                      │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BAD PRACTICES:                                                        │
│                                                                         │
│  ❌ Pre-checked consent boxes                                         │
│  ❌ Hidden consent in terms & conditions                              │
│  ❌ "Take it or leave it" consent                                     │
│  ❌ Making it hard to withdraw consent                                │
│  ❌ Using data for purposes not disclosed                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BEST PRACTICES:                                                       │
│                                                                         │
│  ✓ Clear, plain language explanations                                │
│  ✓ Separate consent for different uses                               │
│  ✓ Easy-to-access privacy settings                                   │
│  ✓ Regular consent renewal                                           │
│  ✓ Clear withdrawal process                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Science Code of Ethics

```
DATA SCIENCE CODE OF ETHICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROFESSIONAL RESPONSIBILITIES:                                        │
│                                                                         │
│  1. HONESTY                                                            │
│     ─────────                                                          │
│     • Jangan memanipulasi hasil                                       │
│     • Akui ketidakpastian dan limitasi                               │
│     • Jangan cherry-pick data                                        │
│                                                                         │
│  2. COMPETENCE                                                         │
│     ────────────                                                       │
│     • Jangan klaim keahlian yang tidak dimiliki                      │
│     • Terus belajar dan update skills                                │
│     • Tahu kapan harus minta bantuan                                 │
│                                                                         │
│  3. TRANSPARENCY                                                       │
│     ─────────────                                                      │
│     • Dokumentasikan metodologi                                      │
│     • Jelaskan keputusan yang diambil                                │
│     • Share code dan data jika memungkinkan                          │
│                                                                         │
│  4. DO NO HARM                                                         │
│     ───────────                                                        │
│     • Pertimbangkan dampak negatif                                   │
│     • Prioritaskan keselamatan pengguna                              │
│     • Speak up jika melihat masalah etis                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ETHICAL CHECKLIST BEFORE DEPLOYMENT:                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  □ Apakah data collection ethical dan legal?                     │ │
│  │  □ Apakah model ditest untuk bias?                               │ │
│  │  □ Siapa yang bisa dirugikan oleh sistem ini?                    │ │
│  │  □ Apakah ada mekanisme appeal/override?                         │ │
│  │  □ Apakah pengguna diberi informed consent?                      │ │
│  │  □ Apakah model explainable?                                     │ │
│  │  □ Bagaimana jika sistem salah?                                  │ │
│  │  □ Apakah monitoring untuk fairness ada?                         │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Case Studies

```
CASE STUDIES IN DATA ETHICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CASE 1: CAMBRIDGE ANALYTICA (2018)                                    │
│  ─────────────────────────────────                                     │
│                                                                         │
│  • Mengumpulkan data 87 juta pengguna Facebook tanpa consent          │
│  • Digunakan untuk political advertising                              │
│  • Mengeksploitasi "friend permissions"                               │
│                                                                         │
│  Lesson: Data consent harus spesifik dan informed.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CASE 2: CREDIT SCORING DISCRIMINATION                                 │
│  ─────────────────────────────────────                                 │
│                                                                         │
│  • Algorithmic credit scoring dapat diskriminatif                     │
│  • Faktor seperti ZIP code = proxy for race                          │
│  • "Proxy discrimination"                                             │
│                                                                         │
│  Lesson: Bahkan tanpa variabel sensitif, bias dapat muncul.          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CASE 3: FACIAL RECOGNITION BANS                                       │
│  ────────────────────────────────                                      │
│                                                                         │
│  • San Francisco, Boston banned facial recognition (2019-2020)        │
│  • Accuracy disparity: 99% white males, 65% dark-skinned females     │
│  • Privacy concerns + bias = moratorium                               │
│                                                                         │
│  Lesson: Teknologi yang tidak akurat untuk semua = tidak adil.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POSITIVE EXAMPLE: SPOTIFY'S FAIRNESS                                  │
│  ─────────────────────────────────────                                 │
│                                                                         │
│  • Mengembangkan "fairness-aware" recommendation                      │
│  • Memastikan artist exposure lebih merata                            │
│  • Balance between popularity dan discovery                          │
│                                                                         │
│  Lesson: Fairness dapat diintegrasikan ke dalam sistem.              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Responsible AI Framework

```
RESPONSIBLE AI FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    RESPONSIBLE AI PILLARS                              │
│                                                                         │
│       ┌────────────────────────────────────────────────────┐          │
│       │                                                    │          │
│       │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │          │
│       │  │FAIRNESS │ │RELIABI- │ │ PRIVACY │ │INCLUSION│  │          │
│       │  │         │ │LITY &   │ │ &       │ │         │  │          │
│       │  │         │ │SAFETY   │ │SECURITY │ │         │  │          │
│       │  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │          │
│       │  ┌─────────┐ ┌─────────┐                          │          │
│       │  │TRANSPA- │ │ACCOUNT- │                          │          │
│       │  │RENCY    │ │ABILITY  │                          │          │
│       │  │         │ │         │                          │          │
│       │  └─────────┘ └─────────┘                          │          │
│       │                                                    │          │
│       └────────────────────────────────────────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MICROSOFT'S RESPONSIBLE AI PRINCIPLES:                                │
│  1. Fairness - AI systems should treat all people fairly              │
│  2. Reliability & Safety - Should perform reliably and safely         │
│  3. Privacy & Security - Should be secure and respect privacy         │
│  4. Inclusiveness - Should empower everyone and engage people         │
│  5. Transparency - Should be understandable                           │
│  6. Accountability - People should be accountable for AI systems      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLEMENTATION:                                                       │
│                                                                         │
│  1. GOVERNANCE                                                         │
│     • AI ethics committee                                             │
│     • Clear policies and guidelines                                   │
│     • Training untuk semua team members                               │
│                                                                         │
│  2. PROCESSES                                                          │
│     • Ethics review before deployment                                 │
│     • Regular bias audits                                             │
│     • Incident response plans                                         │
│                                                                         │
│  3. TOOLS                                                              │
│     • Fairness libraries (Fairlearn, AI Fairness 360)                │
│     • Explainability tools (SHAP, LIME)                              │
│     • Privacy tools (Differential privacy)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Ethical Analysis

```
SOAL:

Analisis kasus berikut dari perspektif etika:

Sebuah perusahaan asuransi kesehatan ingin menggunakan data
dari wearable devices (langkah, detak jantung, pola tidur)
untuk menentukan premi asuransi. Pengguna yang "lebih sehat"
mendapat premi lebih murah.

Jawab:
1. Apa manfaat potensial dari sistem ini?
2. Apa risiko etis yang muncul?
3. Bagaimana ini bisa diskriminatif?
4. Prinsip etika mana yang mungkin dilanggar?
5. Apa rekomendasi Anda?
```

### Latihan 2: Bias Detection

```
SOAL:

Anda diberikan model hiring yang memprediksi apakah
kandidat cocok untuk diundang interview. Model memiliki:
- Overall accuracy: 85%
- Accuracy for men: 90%
- Accuracy for women: 75%

1. Apakah model ini fair? Mengapa?
2. Metrik fairness apa yang dilanggar?
3. Apa langkah yang harus diambil?
```

---

## 12. Rangkuman

```
RINGKASAN ETIKA DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CORE PRINCIPLES                                                    │
│     Privacy, Fairness, Transparency, Accountability                   │
│                                                                         │
│  2. DATA PRIVACY                                                       │
│     • Protect personal data                                           │
│     • Anonymization, pseudonymization                                 │
│     • Differential privacy                                            │
│                                                                         │
│  3. REGULATIONS                                                        │
│     • GDPR (Europe), CCPA (California)                               │
│     • UU PDP (Indonesia)                                              │
│     • Data subject rights                                             │
│                                                                         │
│  4. BIAS                                                               │
│     • Historical, Sampling, Measurement bias                          │
│     • Can amplify societal inequalities                              │
│     • Mitigation: pre/in/post-processing                             │
│                                                                         │
│  5. FAIRNESS                                                           │
│     • Multiple definitions (demographic parity, etc.)                │
│     • Trade-offs exist                                                │
│     • Context-dependent                                               │
│                                                                         │
│  6. TRANSPARENCY                                                       │
│     • Explainability tools: SHAP, LIME                               │
│     • Right to explanation                                            │
│                                                                         │
│  7. RESPONSIBLE AI                                                     │
│     • Governance, processes, tools                                    │
│     • Continuous monitoring                                           │
│     • Human oversight                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Referensi

1. O'Neil, C. (2016). *Weapons of Math Destruction*. Crown Publishing.
2. European Union. (2018). General Data Protection Regulation (GDPR).
3. Microsoft Responsible AI Principles: https://www.microsoft.com/en-us/ai/responsible-ai
4. Fairlearn Documentation: https://fairlearn.org/

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Studi Kasus: Proyek Data Science End-to-End**
- Problem definition
- Full pipeline implementation
- Presentation and storytelling
- Best practices recap
