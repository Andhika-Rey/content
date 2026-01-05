# Teori Antrian
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Advanced
**Keywords:** queueing theory, antrian, waiting line, M/M/1, Kendall notation, arrival rate, service rate

---

## 1. Pendahuluan

```
TEORI ANTRIAN (QUEUEING THEORY)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TEORI ANTRIAN?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Studi matematis tentang WAITING LINES (antrian) untuk        │   │
│  │   menganalisis KINERJA SISTEM yang melayani pelanggan"         │   │
│  │                                                                  │   │
│  │     Kedatangan    →    ANTRIAN    →    Server    →    Keluar   │   │
│  │        λ                 ████████         μ                     │   │
│  │                          ▢ ▢ ▢ ▢                                 │   │
│  │                          Waiting                                │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh Agner Krarup Erlang (1909)                  │   │
│  │  untuk menganalisis sistem telepon                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • Antrian bank, supermarket, rumah sakit                             │
│  • Call center, customer service                                       │
│  • Jaringan komputer, web server                                       │
│  • Produksi manufacturing                                              │
│  • Traffic management                                                   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami komponen sistem antrian                                   │
│  • Menguasai notasi Kendall                                           │
│  • Mampu menganalisis model M/M/1 dan M/M/c                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Komponen Sistem Antrian

```
KOMPONEN SISTEM ANTRIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR SISTEM ANTRIAN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐   ┌─────────────┐   ┌──────────┐   ┌──────────┐  │   │
│  │  │ ARRIVAL  │──►│   WAITING   │──►│ SERVICE  │──►│DEPARTURE │  │   │
│  │  │ PROCESS  │   │    LINE     │   │ PROCESS  │   │          │  │   │
│  │  └──────────┘   └─────────────┘   └──────────┘   └──────────┘  │   │
│  │       λ              Queue            μ                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ARRIVAL PROCESS (Proses Kedatangan)                        │   │
│  │     • Arrival rate (λ): rata-rata kedatangan per satuan waktu │   │
│  │     • Distribusi antar kedatangan (biasanya eksponensial)     │   │
│  │                                                                  │   │
│  │  2. SERVICE PROCESS (Proses Pelayanan)                         │   │
│  │     • Service rate (μ): rata-rata pelayanan per satuan waktu  │   │
│  │     • Waktu pelayanan (biasanya eksponensial)                 │   │
│  │                                                                  │   │
│  │  3. NUMBER OF SERVERS (c)                                       │   │
│  │     • Single server (c = 1)                                    │   │
│  │     • Multiple servers (c > 1)                                 │   │
│  │                                                                  │   │
│  │  4. QUEUE DISCIPLINE (Aturan Antrian)                          │   │
│  │     • FIFO: First In First Out (paling umum)                  │   │
│  │     • LIFO: Last In First Out                                 │   │
│  │     • Priority: berdasarkan prioritas                         │   │
│  │     • Random: acak                                             │   │
│  │                                                                  │   │
│  │  5. SYSTEM CAPACITY (K)                                         │   │
│  │     • Unlimited: antrian tak terbatas                         │   │
│  │     • Limited: maksimum K customer dalam sistem               │   │
│  │                                                                  │   │
│  │  6. CALLING POPULATION (N)                                      │   │
│  │     • Infinite: populasi sumber tak terbatas                  │   │
│  │     • Finite: populasi sumber terbatas                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Notasi Kendall

```
NOTASI KENDALL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT: A/B/c/K/N/D                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A = Distribusi ARRIVAL (antar kedatangan)                     │   │
│  │  B = Distribusi SERVICE (waktu pelayanan)                      │   │
│  │  c = Jumlah SERVERS                                            │   │
│  │  K = Kapasitas SISTEM (default: ∞)                             │   │
│  │  N = Ukuran POPULASI (default: ∞)                              │   │
│  │  D = DISCIPLINE (default: FIFO)                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KODE DISTRIBUSI:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Kode │ Distribusi               │ Keterangan               │    │
│  │───────┼──────────────────────────┼──────────────────────────│    │
│  │   M   │ Markovian (Exponential)  │ Memoryless               │    │
│  │   D   │ Deterministic            │ Waktu konstan            │    │
│  │   Eₖ  │ Erlang-k                 │ k fase eksponensial      │    │
│  │   G   │ General                  │ Distribusi umum          │    │
│  │   GI  │ General Independent      │ Umum independen          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH NOTASI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  M/M/1      = Poisson arrival, Exponential service, 1 server  │   │
│  │  M/M/c      = Poisson arrival, Exponential service, c servers │   │
│  │  M/M/1/K    = ... dengan kapasitas sistem K                   │   │
│  │  M/G/1      = Poisson arrival, General service, 1 server      │   │
│  │  D/D/1      = Deterministic arrival & service, 1 server       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Ukuran Kinerja Sistem

```
UKURAN KINERJA (PERFORMANCE MEASURES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  λ = Arrival rate (rata-rata kedatangan/waktu)                 │   │
│  │  μ = Service rate (rata-rata pelayanan/waktu)                  │   │
│  │  ρ = λ/μ = Traffic intensity (utilisasi)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UKURAN KINERJA:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L  = Rata-rata jumlah customer DALAM SISTEM                   │   │
│  │       (yang menunggu + yang dilayani)                          │   │
│  │                                                                  │   │
│  │  Lq = Rata-rata jumlah customer DALAM ANTRIAN                  │   │
│  │       (hanya yang menunggu)                                    │   │
│  │                                                                  │   │
│  │  W  = Rata-rata WAKTU dalam sistem                             │   │
│  │       (waktu tunggu + waktu pelayanan)                         │   │
│  │                                                                  │   │
│  │  Wq = Rata-rata WAKTU menunggu dalam antrian                   │   │
│  │       (sebelum dilayani)                                       │   │
│  │                                                                  │   │
│  │  Pn = Probabilitas ada tepat n customer dalam sistem          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LITTLE'S LAW:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hubungan fundamental dalam teori antrian:                     │   │
│  │                                                                  │   │
│  │      L = λ × W                                                  │   │
│  │      Lq = λ × Wq                                                │   │
│  │                                                                  │   │
│  │  Jika tahu salah satu dari L dan W, bisa hitung yang lain!    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Model M/M/1

```
MODEL M/M/1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  M/M/1 adalah model antrian paling dasar:                      │   │
│  │  • Arrival: Poisson dengan rate λ                              │   │
│  │  • Service: Exponential dengan rate μ                          │   │
│  │  • Server: 1                                                    │   │
│  │  • Capacity: unlimited                                          │   │
│  │  • Population: infinite                                        │   │
│  │  • Discipline: FIFO                                            │   │
│  │                                                                  │   │
│  │  SYARAT STEADY STATE: ρ = λ/μ < 1                             │   │
│  │  (arrival rate harus kurang dari service rate)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS M/M/1:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Traffic Intensity:                                             │   │
│  │      ρ = λ/μ                                                    │   │
│  │                                                                  │   │
│  │  Probabilitas sistem kosong:                                    │   │
│  │      P₀ = 1 - ρ                                                 │   │
│  │                                                                  │   │
│  │  Probabilitas n customer dalam sistem:                         │   │
│  │      Pn = (1 - ρ) × ρⁿ                                          │   │
│  │                                                                  │   │
│  │  Rata-rata jumlah dalam sistem:                                │   │
│  │      L = λ/(μ - λ) = ρ/(1 - ρ)                                 │   │
│  │                                                                  │   │
│  │  Rata-rata jumlah dalam antrian:                               │   │
│  │      Lq = λ²/[μ(μ - λ)] = ρ²/(1 - ρ)                           │   │
│  │                                                                  │   │
│  │  Rata-rata waktu dalam sistem:                                 │   │
│  │      W = 1/(μ - λ)                                              │   │
│  │                                                                  │   │
│  │  Rata-rata waktu tunggu:                                       │   │
│  │      Wq = λ/[μ(μ - λ)] = ρ/(μ - λ)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Perhitungan M/M/1

```
CONTOH M/M/1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah ATM melayani rata-rata 20 nasabah per jam.             │   │
│  │  Kedatangan Poisson dengan rata-rata 15 nasabah per jam.       │   │
│  │                                                                  │   │
│  │  Hitung:                                                        │   │
│  │  a) Utilisasi sistem                                           │   │
│  │  b) Rata-rata jumlah nasabah dalam sistem                      │   │
│  │  c) Rata-rata waktu dalam sistem                               │   │
│  │  d) Probabilitas tidak ada nasabah                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JAWABAN:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Given: λ = 15/jam, μ = 20/jam                                  │   │
│  │                                                                  │   │
│  │  a) Utilisasi:                                                  │   │
│  │     ρ = λ/μ = 15/20 = 0.75 atau 75%                            │   │
│  │                                                                  │   │
│  │  b) Rata-rata dalam sistem:                                    │   │
│  │     L = ρ/(1-ρ) = 0.75/(1-0.75) = 0.75/0.25 = 3 nasabah       │   │
│  │                                                                  │   │
│  │  c) Rata-rata waktu dalam sistem:                              │   │
│  │     W = 1/(μ-λ) = 1/(20-15) = 1/5 jam = 12 menit              │   │
│  │                                                                  │   │
│  │  d) Probabilitas kosong:                                       │   │
│  │     P₀ = 1 - ρ = 1 - 0.75 = 0.25 atau 25%                     │   │
│  │                                                                  │   │
│  │  TAMBAHAN:                                                      │   │
│  │  Lq = ρ²/(1-ρ) = 0.5625/0.25 = 2.25 nasabah menunggu          │   │
│  │  Wq = Lq/λ = 2.25/15 = 0.15 jam = 9 menit tunggu              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Model M/M/c (Multiple Servers)

```
MODEL M/M/c

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sistem antrian dengan c > 1 servers paralel                   │   │
│  │                                                                  │   │
│  │        ┌──────────┐                                             │   │
│  │        │ Server 1 │                                             │   │
│  │        ├──────────┤                                             │   │
│  │  ──────┤ Server 2 │──────                                       │   │
│  │        ├──────────┤                                             │   │
│  │        │ Server c │                                             │   │
│  │        └──────────┘                                             │   │
│  │                                                                  │   │
│  │  SYARAT STEADY STATE: ρ = λ/(cμ) < 1                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS M/M/c:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Traffic intensity per server:                                  │   │
│  │      ρ = λ/(cμ)                                                 │   │
│  │                                                                  │   │
│  │  Total traffic:                                                 │   │
│  │      r = λ/μ (tanpa pembagi c)                                 │   │
│  │                                                                  │   │
│  │  Probabilitas sistem kosong:                                    │   │
│  │      P₀ = 1 / [Σ(r^n/n!) + (r^c/c!) × (1/(1-ρ))]              │   │
│  │           n=0 sampai c-1                                       │   │
│  │                                                                  │   │
│  │  Rata-rata dalam antrian:                                      │   │
│  │      Lq = (P₀ × r^c × ρ) / (c! × (1-ρ)²)                       │   │
│  │                                                                  │   │
│  │  GUNAKAN Little's Law untuk L, W, Wq                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh M/M/c

```
CONTOH M/M/c

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah bank memiliki 3 teller.                                │   │
│  │  Kedatangan: 40 nasabah/jam (Poisson)                          │   │
│  │  Pelayanan: 15 nasabah/jam per teller (Exponential)            │   │
│  │                                                                  │   │
│  │  Bandingkan dengan kondisi jika hanya 2 teller!                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JAWABAN:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Given: λ = 40, μ = 15, c = 3                                  │   │
│  │                                                                  │   │
│  │  r = λ/μ = 40/15 = 2.67                                        │   │
│  │  ρ = λ/(cμ) = 40/(3×15) = 40/45 = 0.889 (< 1 ✓)               │   │
│  │                                                                  │   │
│  │  Dengan c = 3:                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  P₀ ≈ 0.045                                              │  │   │
│  │  │  Lq ≈ 3.51 nasabah dalam antrian                         │  │   │
│  │  │  Wq ≈ 5.27 menit waktu tunggu                            │  │   │
│  │  │  L ≈ 6.18 nasabah dalam sistem                           │  │   │
│  │  │  W ≈ 9.27 menit waktu total                              │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  Dengan c = 2: ρ = 40/30 = 1.33 > 1                           │   │
│  │  → TIDAK STABLE! Antrian akan terus bertambah tanpa batas!    │   │
│  │                                                                  │   │
│  │  KESIMPULAN: Minimal butuh 3 teller untuk sistem stabil       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Model M/M/1/K (Finite Capacity)

```
MODEL M/M/1/K (KAPASITAS TERBATAS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sistem dengan kapasitas maksimum K customer                   │   │
│  │  Customer yang datang saat sistem penuh akan DITOLAK           │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Barbershop dengan ruang tunggu terbatas                     │   │
│  │  • Buffer dalam jaringan komputer                              │   │
│  │  • Parkir dengan slot terbatas                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS M/M/1/K:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika ρ ≠ 1:                                                    │   │
│  │                                                                  │   │
│  │  Probabilitas n customer:                                      │   │
│  │      Pn = [(1-ρ)/(1-ρ^(K+1))] × ρⁿ    untuk n = 0, 1, ..., K  │   │
│  │                                                                  │   │
│  │  Probabilitas penolakan (sistem penuh):                        │   │
│  │      PK = probabilitas n = K                                   │   │
│  │                                                                  │   │
│  │  Effective arrival rate:                                       │   │
│  │      λₑ = λ × (1 - PK)                                         │   │
│  │                                                                  │   │
│  │  Rata-rata dalam sistem:                                       │   │
│  │      L = ρ/(1-ρ) - (K+1)ρ^(K+1)/(1-ρ^(K+1))                   │   │
│  │                                                                  │   │
│  │  CATATAN: Model ini SELALU stable karena kapasitas terbatas   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Optimisasi Sistem Antrian

```
OPTIMISASI SISTEM ANTRIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TRADE-OFF:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Cost of SERVICE           vs        Cost of WAITING           │   │
│  │  (biaya server)                      (biaya menunggu)          │   │
│  │                                                                  │   │
│  │  Lebih banyak server:               Lebih sedikit server:      │   │
│  │  • Biaya operasional tinggi        • Antrian panjang           │   │
│  │  • Waktu tunggu pendek             • Customer tidak puas       │   │
│  │  • Server idle time tinggi         • Potensi kehilangan sales │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL BIAYA:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Total Cost = Service Cost + Waiting Cost                      │   │
│  │                                                                  │   │
│  │  TC(c) = Cs × c + Cw × L(c)                                    │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  Cs = biaya per server per satuan waktu                        │   │
│  │  Cw = biaya menunggu per customer per satuan waktu             │   │
│  │  c  = jumlah servers                                           │   │
│  │  L(c) = rata-rata customer dalam sistem dengan c servers       │   │
│  │                                                                  │   │
│  │  TUJUAN: Cari c* yang MINIMIZE TC(c)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ANALISIS:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Servers │   L    │ Service Cost │ Waiting Cost │ Total Cost │    │
│  │──────────┼────────┼──────────────┼──────────────┼────────────│    │
│  │    2     │  4.0   │    200       │    400       │    600     │    │
│  │    3     │  1.5   │    300       │    150       │    450 ✓  │    │
│  │    4     │  0.8   │    400       │     80       │    480     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Optimal: c* = 3 servers (minimum total cost)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEORI ANTRIAN:                                                         │
│  • Studi matematis tentang waiting lines                              │
│  • Komponen: arrival, service, servers, discipline, capacity          │
│                                                                         │
│  NOTASI KENDALL:                                                        │
│  • A/B/c/K/N/D                                                        │
│  • M = Markovian (Exponential), D = Deterministic, G = General        │
│                                                                         │
│  UKURAN KINERJA:                                                        │
│  • L, Lq = jumlah dalam sistem/antrian                               │
│  • W, Wq = waktu dalam sistem/antrian                                │
│  • Little's Law: L = λW, Lq = λWq                                    │
│                                                                         │
│  MODEL M/M/1:                                                           │
│  • ρ = λ/μ < 1 untuk stable                                          │
│  • L = ρ/(1-ρ), W = 1/(μ-λ)                                          │
│                                                                         │
│  MODEL M/M/c:                                                           │
│  • ρ = λ/(cμ) < 1 untuk stable                                       │
│  • Rumus lebih kompleks, menggunakan P₀                               │
│                                                                         │
│  OPTIMISASI:                                                            │
│  • Trade-off: service cost vs waiting cost                            │
│  • Cari jumlah server optimal c*                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Sebuah toko memiliki 1 kasir dengan:
   - Kedatangan: 10 pelanggan/jam
   - Pelayanan: 12 pelanggan/jam
   
   Hitung:
   a) Utilisasi
   b) Rata-rata pelanggan dalam antrian
   c) Rata-rata waktu tunggu

2. Jelaskan arti notasi M/M/3/20!

3. Sebuah call center menerima 60 panggilan/jam.
   Rata-rata panggilan dilayani 4 menit.
   Berapa minimal operator yang dibutuhkan?

4. Apa dampak jika ρ > 1 dalam sistem antrian?

5. Sebutkan 3 contoh aplikasi teori antrian!
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction
3. Gross, D. & Harris, C.M. - Fundamentals of Queueing Theory

---

## 14. Topik Selanjutnya

**Integer Programming**
- IP formulation
- Binary variables
- Branch and Bound method
