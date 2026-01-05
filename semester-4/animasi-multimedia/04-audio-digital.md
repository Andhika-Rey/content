# Audio Digital
**Persona:** Ir. Made Sudarma, S.Sn., M.Ds.
**Mata Kuliah:** Animasi dan Multimedia
**Code:** 00007
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** audio, sound, sampling, bit depth, WAV, MP3, codec, frequency, waveform

---

## 1. Pendahuluan

```
AUDIO DIGITAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU AUDIO DIGITAL?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Audio Digital = Suara yang dikonversi ke bentuk digital       │   │
│  │                  (urutan angka biner)                           │   │
│  │                                                                  │   │
│  │  Proses:                                                        │   │
│  │  Suara (Analog) → ADC → Data Digital → Storage                │   │
│  │                                                                  │   │
│  │  ADC = Analog-to-Digital Converter                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERAN AUDIO DALAM MULTIMEDIA:                                          │
│  • Menambah dimensi emosional                                         │
│  • Memperjelas informasi (narasi)                                     │
│  • Memberikan feedback (UI sounds)                                    │
│  • Meningkatkan immersion (game, VR)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Suara

```
SIFAT-SIFAT SUARA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SUARA = GELOMBANG                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Amplitude (Volume)                                          │   │
│  │          ↑                                                      │   │
│  │       ┌──┼──┐     ┌──────┐                                     │   │
│  │      /   │   \   /        \                                    │   │
│  │  ───┼────┼────┼─┼──────────┼─────→ Time                       │   │
│  │      \   │   / │ \        /                                    │   │
│  │       └──┼──┘  │  └──────┘                                     │   │
│  │          │     │                                                │   │
│  │          │←───►│                                                │   │
│  │         Wavelength / Period                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAMETER SUARA:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Parameter   │  Satuan  │  Deskripsi                          │    │
│  │  ────────────┼──────────┼─────────────────────────────────────│    │
│  │  Frequency   │  Hz      │  Jumlah gelombang per detik         │    │
│  │  Amplitude   │  dB      │  Tinggi gelombang (volume)          │    │
│  │  Wavelength  │  meter   │  Panjang satu gelombang             │    │
│  │  Phase       │  degree  │  Posisi dalam siklus                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  FREQUENCY DAN PITCH:                                                   │
│  • Frekuensi rendah (20-250 Hz): Bass, suara rendah                   │
│  • Frekuensi menengah (250-4000 Hz): Voice, instrumen                 │
│  • Frekuensi tinggi (4000-20000 Hz): Treble, suara tinggi            │
│  • Human hearing range: 20 Hz - 20,000 Hz (20 kHz)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Digitalisasi Audio

```
PROSES DIGITALISASI (ADC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DUALANGKAH UTAMA:                                                      │
│                                                                         │
│  1. SAMPLING (Pencuplikan)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mengambil nilai amplitudo pada interval waktu tertentu        │   │
│  │                                                                  │   │
│  │  Analog waveform:       Sampled:                               │   │
│  │       ╭───╮                  •                                 │   │
│  │      ╱     ╲             •       •                             │   │
│  │  ───╱───────╲───     •             •                          │   │
│  │              ╲      •                 •                        │   │
│  │               ╰─       (discrete points)                       │   │
│  │                                                                  │   │
│  │  Sampling Rate = Jumlah sampel per detik                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. QUANTIZATION (Kuantisasi)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mengkonversi nilai sampel ke nilai digital terdekat           │   │
│  │                                                                  │   │
│  │  Level 7 ─── • ─────────────                                   │   │
│  │  Level 6 ───────────────────                                   │   │
│  │  Level 5 ───── • ───────────                                   │   │
│  │  Level 4 ─────────────── • ─                                   │   │
│  │  Level 3 ───────────────────                                   │   │
│  │            (nilai dibulatkan ke level terdekat)                │   │
│  │                                                                  │   │
│  │  Bit Depth = Jumlah level yang tersedia                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Sampling Rate

```
SAMPLING RATE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah sampel yang diambil per detik                               │
│  • Satuan: Hz (Hertz) atau kHz (kilohertz)                            │
│  • Semakin tinggi = semakin akurat representasi                       │
│                                                                         │
│  NYQUIST THEOREM:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sampling Rate ≥ 2 × Frekuensi Tertinggi                       │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  Human hearing max = 20 kHz                                    │   │
│  │  Sampling Rate minimal = 2 × 20 kHz = 40 kHz                   │   │
│  │  CD Quality = 44.1 kHz (sedikit lebih tinggi)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR SAMPLING RATE:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Rate        │  Penggunaan                                    │    │
│  │  ────────────┼────────────────────────────────────────────────│    │
│  │  8 kHz       │  Telepon, voice chat (low quality)             │    │
│  │  22.05 kHz   │  FM radio                                      │    │
│  │  44.1 kHz    │  CD Audio (standard)                           │    │
│  │  48 kHz      │  DVD, Video production, professional           │    │
│  │  96 kHz      │  Hi-Res Audio, studio recording                │    │
│  │  192 kHz     │  Ultra Hi-Res (audiophile)                     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Bit Depth

```
BIT DEPTH (RESOLUTION)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah bit untuk menyimpan setiap sampel                           │
│  • Menentukan jumlah level amplitudo                                  │
│  • Mempengaruhi dynamic range dan noise floor                         │
│                                                                         │
│  PERHITUNGAN LEVEL:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jumlah Level = 2^(bit depth)                                  │   │
│  │                                                                  │   │
│  │  8-bit  = 2^8  = 256 levels                                    │   │
│  │  16-bit = 2^16 = 65,536 levels                                 │   │
│  │  24-bit = 2^24 = 16,777,216 levels                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR BIT DEPTH:                                                     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Bit Depth  │  Dynamic Range  │  Penggunaan                   │    │
│  │  ───────────┼─────────────────┼───────────────────────────────│    │
│  │  8-bit      │  48 dB          │  Low quality, voice           │    │
│  │  16-bit     │  96 dB          │  CD Audio (standard)          │    │
│  │  24-bit     │  144 dB         │  Professional recording       │    │
│  │  32-bit     │  192 dB         │  Studio mastering             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  DYNAMIC RANGE:                                                         │
│  • Rentang antara suara terkecil dan terbesar                         │
│  • 16-bit: 96 dB (cukup untuk kebanyakan musik)                       │
│  • 24-bit: 144 dB (lebih dari kemampuan telinga manusia)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Channels (Mono/Stereo)

```
AUDIO CHANNELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS CHANNEL:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MONO (1 Channel):                                              │   │
│  │  ┌─────────────────────────────────────────────┐               │   │
│  │  │           Single Audio Signal               │               │   │
│  │  │              ┌─────┐                        │               │   │
│  │  │              │  🔊  │                        │               │   │
│  │  │              └─────┘                        │               │   │
│  │  │        (suara sama di semua speaker)       │               │   │
│  │  └─────────────────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │  STEREO (2 Channels):                                           │   │
│  │  ┌─────────────────────────────────────────────┐               │   │
│  │  │    Left Channel    │    Right Channel      │               │   │
│  │  │       ┌─────┐           ┌─────┐            │               │   │
│  │  │       │ 🔊L │           │ 🔊R │            │               │   │
│  │  │       └─────┘           └─────┘            │               │   │
│  │  │    (suara berbeda, menciptakan ruang)      │               │   │
│  │  └─────────────────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │  SURROUND (5.1, 7.1):                                           │   │
│  │  ┌─────────────────────────────────────────────┐               │   │
│  │  │  5.1 = FL, FR, C, LFE, SL, SR              │               │   │
│  │  │  7.1 = 5.1 + 2 rear channels               │               │   │
│  │  │       (untuk home theater, gaming)         │               │   │
│  │  └─────────────────────────────────────────────┘               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERHITUNGAN FILE SIZE:                                                 │
│  File Size = Sampling Rate × Bit Depth × Channels × Duration          │
│                                                                         │
│  Contoh: 1 menit audio CD quality (44.1 kHz, 16-bit, stereo)          │
│  = 44100 × 16 × 2 × 60 = 84,672,000 bits = 10.58 MB                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Format Audio

```
FORMAT FILE AUDIO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNCOMPRESSED (Lossless):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  WAV (.wav):                                                    │   │
│  │  • Format standar Windows                                      │   │
│  │  • Uncompressed, file size besar                               │   │
│  │  • Best for editing dan production                            │   │
│  │                                                                  │   │
│  │  AIFF (.aiff):                                                  │   │
│  │  • Format standar Mac                                          │   │
│  │  • Mirip WAV, uncompressed                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOSSLESS COMPRESSED:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FLAC (.flac):                                                  │   │
│  │  • Free Lossless Audio Codec                                   │   │
│  │  • 50-60% ukuran WAV, kualitas identik                        │   │
│  │  • Open-source, populer untuk audiophile                      │   │
│  │                                                                  │   │
│  │  ALAC (.m4a):                                                   │   │
│  │  • Apple Lossless Audio Codec                                  │   │
│  │  • Native support di Apple devices                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOSSY COMPRESSED:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MP3 (.mp3):                                                    │   │
│  │  • Paling populer, kompatibilitas tinggi                      │   │
│  │  • Bitrate: 128-320 kbps                                       │   │
│  │  • ~10% ukuran WAV                                             │   │
│  │                                                                  │   │
│  │  AAC (.m4a, .aac):                                              │   │
│  │  • Lebih efisien dari MP3                                      │   │
│  │  • Standar untuk iTunes, YouTube                              │   │
│  │                                                                  │   │
│  │  OGG Vorbis (.ogg):                                             │   │
│  │  • Open-source alternative to MP3                              │   │
│  │  • Kualitas lebih baik di bitrate rendah                      │   │
│  │                                                                  │   │
│  │  Opus (.opus):                                                  │   │
│  │  • Modern, sangat efisien                                      │   │
│  │  • Bagus untuk streaming dan VoIP                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Audio Bitrate

```
BITRATE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah data audio per detik                                        │
│  • Satuan: kbps (kilobits per second)                                 │
│  • Semakin tinggi = kualitas lebih baik, file lebih besar             │
│                                                                         │
│  JENIS BITRATE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CBR (Constant Bit Rate):                                       │   │
│  │  • Bitrate sama sepanjang file                                 │   │
│  │  • Predictable file size                                       │   │
│  │  • ──────────────────────────── (rata)                        │   │
│  │                                                                  │   │
│  │  VBR (Variable Bit Rate):                                       │   │
│  │  • Bitrate berubah sesuai kompleksitas                        │   │
│  │  • More efficient, better quality                              │   │
│  │  • ──╱╲──╲╱──────╱╲╲╱──── (bervariasi)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR BITRATE MP3:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Bitrate    │  Kualitas           │  Penggunaan               │    │
│  │  ───────────┼─────────────────────┼───────────────────────────│    │
│  │  64 kbps    │  Poor               │  Voice, podcast           │    │
│  │  128 kbps   │  Acceptable         │  Casual listening         │    │
│  │  192 kbps   │  Good               │  Good quality             │    │
│  │  256 kbps   │  Very Good          │  High quality             │    │
│  │  320 kbps   │  Excellent (max)    │  Near CD quality          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Audio Editing

```
AUDIO EDITING SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROFESSIONAL:                                                          │
│  • Adobe Audition                                                      │
│  • Pro Tools (industry standard)                                      │
│  • Logic Pro (Mac)                                                    │
│  • Ableton Live                                                       │
│                                                                         │
│  FREE/OPEN SOURCE:                                                      │
│  • Audacity (recommended for beginners)                               │
│  • GarageBand (Mac, free)                                             │
│  • LMMS                                                               │
│                                                                         │
│  OPERASI DASAR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Cut/Copy/Paste : Potong dan susun audio                     │   │
│  │  • Trim           : Hapus bagian tidak perlu                   │   │
│  │  • Fade In/Out    : Transisi volume halus                      │   │
│  │  • Normalize      : Sesuaikan volume maksimum                  │   │
│  │  • Noise Reduction: Kurangi noise latar                        │   │
│  │  • Equalization   : Atur frekuensi tertentu                    │   │
│  │  • Compression    : Ratakan dynamic range                      │   │
│  │  • Reverb/Effects : Tambah efek ruangan                        │   │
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
│  DIGITALISASI AUDIO:                                                    │
│  • Sampling: Ambil nilai pada interval waktu                          │
│  • Quantization: Konversi ke nilai digital                            │
│                                                                         │
│  PARAMETER KUALITAS:                                                    │
│  • Sampling Rate: 44.1 kHz (CD), 48 kHz (video)                       │
│  • Bit Depth: 16-bit (CD), 24-bit (pro)                               │
│  • Channels: Mono, Stereo, Surround                                   │
│                                                                         │
│  FORMAT:                                                                │
│  • Uncompressed: WAV, AIFF                                            │
│  • Lossless: FLAC, ALAC                                               │
│  • Lossy: MP3, AAC, OGG, Opus                                         │
│                                                                         │
│  BITRATE:                                                               │
│  • 128 kbps: Acceptable                                               │
│  • 320 kbps: Excellent (MP3 max)                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan proses digitalisasi audio (sampling dan quantization)!

2. Apa itu Nyquist Theorem? Mengapa CD menggunakan 44.1 kHz?

3. Bandingkan format WAV, FLAC, dan MP3!

4. Hitung ukuran file audio: 3 menit, 48 kHz, 16-bit, stereo!

5. Kapan menggunakan lossless dan kapan lossy?
```

---

## 12. Referensi

1. Pohlmann, K. - Principles of Digital Audio
2. Audacity Documentation

---

## 13. Topik Selanjutnya

**Video Digital**
- Frame rate dan resolusi
- Codec dan container
- Video compression
- Video editing basics
