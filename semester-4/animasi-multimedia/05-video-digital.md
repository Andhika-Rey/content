# Video Digital
**Persona:** Ir. Made Sudarma, S.Sn., M.Ds.
**Mata Kuliah:** Animasi dan Multimedia
**Code:** 00007
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** video, frame rate, codec, container, resolution, compression, H.264, H.265, encoding

---

## 1. Pendahuluan

```
VIDEO DIGITAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU VIDEO DIGITAL?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Video = Rangkaian gambar (frame) yang ditampilkan              │   │
│  │          secara berurutan dengan kecepatan tertentu,            │   │
│  │          menciptakan ilusi gerakan                               │   │
│  │                                                                  │   │
│  │  Digital Video = Video yang disimpan dalam format digital       │   │
│  │                                                                  │   │
│  │  Komponen:                                                       │   │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐                       │   │
│  │  │ Frame 1 │ → │ Frame 2 │ → │ Frame 3 │ → ... + AUDIO        │   │
│  │  └─────────┘   └─────────┘   └─────────┘                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN:                                                            │
│  • Film dan TV                                                        │
│  • Streaming (YouTube, Netflix)                                       │
│  • Video conference                                                   │
│  • Gaming dan esports                                                 │
│  • Social media content                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Frame Rate

```
FRAME RATE (FPS - Frames Per Second)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah frame yang ditampilkan per detik                            │
│  • Menentukan seberapa smooth gerakan terlihat                        │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  24 fps (1 detik):                                              │   │
│  │  [1][2][3][4][5][6][7][8][9]...[24]                             │   │
│  │                                                                  │   │
│  │  60 fps (1 detik):                                              │   │
│  │  [1][2][3][4][5][6][7][8][9]...[60]                             │   │
│  │  (lebih banyak frame = lebih smooth)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR FRAME RATE:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  FPS        │  Penggunaan                                     │    │
│  │  ───────────┼─────────────────────────────────────────────────│    │
│  │  24 fps     │  Film/Cinema (cinematic look)                   │    │
│  │  25 fps     │  PAL TV (Eropa, Asia)                           │    │
│  │  30 fps     │  NTSC TV, YouTube, streaming                    │    │
│  │  48 fps     │  High Frame Rate cinema                         │    │
│  │  60 fps     │  Smooth video, gaming, sports                   │    │
│  │  120 fps    │  Slow motion, VR                                │    │
│  │  240+ fps   │  Super slow motion                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CATATAN:                                                               │
│  • Frame rate lebih tinggi = file lebih besar                         │
│  • 24/30 fps cukup untuk kebanyakan konten                            │
│  • 60 fps untuk action, gaming, sports                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Resolusi Video

```
RESOLUSI VIDEO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah pixel horizontal × vertikal                                 │
│  • Semakin tinggi = semakin detail dan tajam                          │
│                                                                         │
│  STANDAR RESOLUSI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SD (Standard Definition):                                      │   │
│  │  • 480p: 640 × 480 (DVD)                                       │   │
│  │  • 576p: 720 × 576 (PAL DVD)                                   │   │
│  │                                                                  │   │
│  │  HD (High Definition):                                          │   │
│  │  • 720p: 1280 × 720 (HD Ready)                                 │   │
│  │  • 1080p: 1920 × 1080 (Full HD)  ← Most common                 │   │
│  │  • 1080i: Interlaced (TV broadcast)                            │   │
│  │                                                                  │   │
│  │  UHD (Ultra High Definition):                                   │   │
│  │  • 4K: 3840 × 2160 (UHD)                                       │   │
│  │  • 4K DCI: 4096 × 2160 (Cinema)                                │   │
│  │  • 8K: 7680 × 4320                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN VISUAL:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                      8K (7680×4320)                    │    │   │
│  │  │  ┌──────────────────────────────────────────────┐      │    │   │
│  │  │  │              4K (3840×2160)                  │      │    │   │
│  │  │  │  ┌────────────────────────────────┐          │      │    │   │
│  │  │  │  │        1080p (1920×1080)       │          │      │    │   │
│  │  │  │  │  ┌──────────────────┐          │          │      │    │   │
│  │  │  │  │  │   720p (1280×720)│          │          │      │    │   │
│  │  │  │  │  └──────────────────┘          │          │      │    │   │
│  │  │  │  └────────────────────────────────┘          │      │    │   │
│  │  │  └──────────────────────────────────────────────┘      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Aspect Ratio

```
ASPECT RATIO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Perbandingan lebar dan tinggi frame                                │
│  • Menentukan bentuk visual video                                     │
│                                                                         │
│  STANDAR ASPECT RATIO:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  4:3 (1.33:1) - Standard/Academy:                              │   │
│  │  ┌──────────────────┐                                          │   │
│  │  │                  │  TV lama, komputer lama                  │   │
│  │  │                  │                                          │   │
│  │  └──────────────────┘                                          │   │
│  │                                                                  │   │
│  │  16:9 (1.78:1) - Widescreen:                                   │   │
│  │  ┌──────────────────────────────┐                              │   │
│  │  │                              │  TV modern, YouTube,         │   │
│  │  └──────────────────────────────┘  smartphone landscape        │   │
│  │                                                                  │   │
│  │  21:9 (2.35:1) - Ultrawide/Cinemascope:                        │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │                                        │  Film cinema      │   │
│  │  └────────────────────────────────────────┘                    │   │
│  │                                                                  │   │
│  │  9:16 - Vertical/Portrait:                                      │   │
│  │  ┌────────┐                                                     │   │
│  │  │        │  TikTok, Instagram Reels,                          │   │
│  │  │        │  YouTube Shorts                                    │   │
│  │  │        │                                                     │   │
│  │  └────────┘                                                     │   │
│  │                                                                  │   │
│  │  1:1 - Square:                                                  │   │
│  │  ┌──────────┐                                                   │   │
│  │  │          │  Instagram posts                                 │   │
│  │  └──────────┘                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Codec vs Container

```
CODEC DAN CONTAINER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERBEDAAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CODEC (Coder-Decoder):                                         │   │
│  │  • Algoritma untuk compress/decompress video                   │   │
│  │  • Menentukan kualitas dan ukuran file                         │   │
│  │  • Contoh: H.264, H.265, VP9, AV1                              │   │
│  │                                                                  │   │
│  │  CONTAINER (Format):                                            │   │
│  │  • Wadah yang menampung video, audio, subtitle                 │   │
│  │  • Struktur file                                               │   │
│  │  • Contoh: MP4, MKV, AVI, MOV, WebM                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Container = Kotak/Box                                          │   │
│  │  Codec = Cara mengemas isi kotak                               │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────┐                  │   │
│  │  │  Container (.mp4)                        │                  │   │
│  │  │  ┌──────────────────────────────────┐   │                  │   │
│  │  │  │  Video Stream (H.264 codec)      │   │                  │   │
│  │  │  └──────────────────────────────────┘   │                  │   │
│  │  │  ┌──────────────────────────────────┐   │                  │   │
│  │  │  │  Audio Stream (AAC codec)        │   │                  │   │
│  │  │  └──────────────────────────────────┘   │                  │   │
│  │  │  ┌──────────────────────────────────┐   │                  │   │
│  │  │  │  Subtitle (SRT)                  │   │                  │   │
│  │  │  └──────────────────────────────────┘   │                  │   │
│  │  └──────────────────────────────────────────┘                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Video Codecs

```
POPULAR VIDEO CODECS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  H.264 (AVC - Advanced Video Coding):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • PALING POPULER, universal compatibility                     │   │
│  │  • Digunakan oleh: YouTube, Blu-ray, streaming                │   │
│  │  • Hardware acceleration di hampir semua device              │   │
│  │  • Balance antara kualitas dan ukuran                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  H.265 (HEVC - High Efficiency Video Coding):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • 50% lebih efisien dari H.264                                │   │
│  │  • Cocok untuk 4K dan 8K                                       │   │
│  │  • Hardware support growing                                    │   │
│  │  • Masih ada licensing issues                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VP9 (Google):                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Open-source, royalty-free                                   │   │
│  │  • Digunakan YouTube untuk 4K                                  │   │
│  │  • Kualitas mirip H.265                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AV1 (Alliance for Open Media):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Next-gen, open-source                                       │   │
│  │  • 30% lebih efisien dari H.265                               │   │
│  │  • Netflix, YouTube mulai mengadopsi                          │   │
│  │  • Encoding masih lambat                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Codec    │  Efficiency  │  License     │  Support            │    │
│  │  ─────────┼──────────────┼──────────────┼─────────────────────│    │
│  │  H.264    │  Baseline    │  Licensed    │  Universal          │    │
│  │  H.265    │  +50%        │  Licensed    │  Growing            │    │
│  │  VP9      │  +50%        │  Free        │  Good (Google)      │    │
│  │  AV1      │  +70-80%     │  Free        │  Growing            │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Container Formats

```
CONTAINER FORMATS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MP4 (.mp4, .m4v):                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Paling universal dan kompatibel                             │   │
│  │  • Standar untuk web, streaming, mobile                       │   │
│  │  • Video: H.264, H.265  |  Audio: AAC                         │   │
│  │  • Recommended for most use cases                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MKV (Matroska):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Open-source, sangat fleksibel                               │   │
│  │  • Support banyak codec dan multiple tracks                   │   │
│  │  • Bagus untuk archival dan penyimpanan                       │   │
│  │  • Kurang support di Apple devices                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MOV (QuickTime):                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Native Apple format                                         │   │
│  │  • Standar di Final Cut Pro                                    │   │
│  │  • High quality, file size besar                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WebM:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Optimized untuk web                                         │   │
│  │  • Video: VP8, VP9, AV1  |  Audio: Opus, Vorbis               │   │
│  │  • Open format, royalty-free                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AVI (legacy):                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Format lama Windows                                         │   │
│  │  • Kurang efisien, file size besar                            │   │
│  │  • Tidak recommended untuk penggunaan baru                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Video Compression

```
KOMPRESI VIDEO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA KOMPRESI PENTING?                                              │
│  Uncompressed 1 menit video 1080p 30fps ≈ 10 GB!                       │
│  Dengan kompresi: ~100-200 MB                                          │
│                                                                         │
│  TEKNIK KOMPRESI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INTRA-FRAME (Spatial):                                         │   │
│  │  • Kompresi dalam satu frame                                   │   │
│  │  • Seperti JPEG compression                                    │   │
│  │  • I-Frame (Keyframe)                                          │   │
│  │                                                                  │   │
│  │  INTER-FRAME (Temporal):                                        │   │
│  │  • Kompresi antar frame                                        │   │
│  │  • Hanya menyimpan perubahan                                   │   │
│  │  • P-Frame, B-Frame                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FRAME TYPES (GOP - Group of Pictures):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  I-Frame (Intra/Keyframe):                                      │   │
│  │  • Complete picture                                             │   │
│  │  • Reference untuk frame lain                                  │   │
│  │  • Ukuran paling besar                                         │   │
│  │                                                                  │   │
│  │  P-Frame (Predicted):                                           │   │
│  │  • Menyimpan perbedaan dari I/P sebelumnya                    │   │
│  │  • Ukuran lebih kecil                                          │   │
│  │                                                                  │   │
│  │  B-Frame (Bidirectional):                                       │   │
│  │  • Reference dari frame sebelum DAN sesudah                   │   │
│  │  • Ukuran paling kecil                                         │   │
│  │                                                                  │   │
│  │  Contoh GOP:                                                    │   │
│  │  [I] [B] [B] [P] [B] [B] [P] [B] [B] [I] ...                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Video Bitrate

```
VIDEO BITRATE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  • Jumlah data video per detik                                        │
│  • Satuan: Mbps (Megabits per second)                                 │
│  • Higher bitrate = better quality = larger file                      │
│                                                                         │
│  REKOMENDASI BITRATE (H.264):                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Resolusi     │  30 fps      │  60 fps      │  Usage          │    │
│  │  ─────────────┼──────────────┼──────────────┼─────────────────│    │
│  │  720p         │  5 Mbps      │  7.5 Mbps    │  Streaming      │    │
│  │  1080p        │  8 Mbps      │  12 Mbps     │  YouTube        │    │
│  │  1440p (2K)   │  16 Mbps     │  24 Mbps     │  High quality   │    │
│  │  2160p (4K)   │  35-45 Mbps  │  53-68 Mbps  │  Premium        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BITRATE MODES:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CBR (Constant Bit Rate):                                       │   │
│  │  • Bitrate tetap sepanjang video                               │   │
│  │  • Predictable file size                                       │   │
│  │  • Baik untuk streaming                                        │   │
│  │                                                                  │   │
│  │  VBR (Variable Bit Rate):                                       │   │
│  │  • Bitrate berubah sesuai scene complexity                    │   │
│  │  • More efficient, better quality                              │   │
│  │  • Preference untuk delivery                                   │   │
│  │                                                                  │   │
│  │  CRF (Constant Rate Factor):                                    │   │
│  │  • Target quality level (0-51)                                 │   │
│  │  • Lower = better quality, larger file                         │   │
│  │  • Recommended: CRF 18-23                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Video Editing Software

```
VIDEO EDITING SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROFESSIONAL:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Adobe Premiere Pro: Industry standard, subscription         │   │
│  │  • Final Cut Pro: Mac, one-time purchase                       │   │
│  │  • DaVinci Resolve: Free version available, color grading     │   │
│  │  • Avid Media Composer: Film/TV industry                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONSUMER/PROSUMER:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Adobe Premiere Elements                                      │   │
│  │  • iMovie (Mac, free)                                          │   │
│  │  • Filmora                                                      │   │
│  │  • Camtasia (screen recording + editing)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FREE/OPEN SOURCE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • DaVinci Resolve (free version)                              │   │
│  │  • Kdenlive                                                     │   │
│  │  • Shotcut                                                      │   │
│  │  • OpenShot                                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ONLINE/BROWSER-BASED:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Clipchamp (Microsoft)                                        │   │
│  │  • CapCut (web version)                                        │   │
│  │  • Canva Video                                                  │   │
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
│  FRAME RATE:                                                            │
│  • 24 fps: Cinema  |  30 fps: Web  |  60 fps: Smooth/Gaming           │
│                                                                         │
│  RESOLUSI:                                                              │
│  • 720p: HD  |  1080p: Full HD  |  4K: UHD                            │
│                                                                         │
│  ASPECT RATIO:                                                          │
│  • 16:9: Standard  |  9:16: Vertical  |  21:9: Cinema                 │
│                                                                         │
│  CODEC vs CONTAINER:                                                    │
│  • Codec: Algoritma kompresi (H.264, H.265)                           │
│  • Container: Format file (MP4, MKV, WebM)                            │
│                                                                         │
│  COMPRESSION:                                                           │
│  • I-Frame: Keyframe (complete)                                       │
│  • P-Frame: Predicted (dari sebelumnya)                               │
│  • B-Frame: Bidirectional (paling efisien)                            │
│                                                                         │
│  REKOMENDASI:                                                           │
│  • Format: MP4 dengan H.264 (universal)                               │
│  • Future: H.265 atau AV1 untuk efisiensi                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan frame rate 24, 30, dan 60 fps!

2. Apa perbedaan CODEC dan CONTAINER? Berikan contoh!

3. Bandingkan H.264 dan H.265!

4. Jelaskan perbedaan I-Frame, P-Frame, dan B-Frame!

5. Format video apa yang paling cocok untuk upload YouTube?
```

---

## 13. Referensi

1. Poynton, C. - Digital Video and HD
2. YouTube Creator Academy

---

## 14. Topik Selanjutnya

**Prinsip Animasi Dasar**
- 12 Principles of Animation
- Timing dan Spacing
- Storyboarding
