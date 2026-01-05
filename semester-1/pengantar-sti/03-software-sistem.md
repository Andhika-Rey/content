# Software dan Sistem Operasi
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** software, sistem operasi, Windows, Linux, macOS, aplikasi, program, OS

---

## 1. Pendahuluan

```
SOFTWARE - PERANGKAT LUNAK KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Software adalah kumpulan instruksi (program) yang memberitahu         │
│  hardware apa yang harus dilakukan. Tanpa software, hardware           │
│  hanyalah sekumpulan komponen elektronik yang tidak berguna.          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HUBUNGAN HARDWARE DAN SOFTWARE:                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        USER                                     │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │          APPLICATION SOFTWARE                           │   │   │
│  │  │   (Browser, Office, Games, IDE)                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │          SYSTEM SOFTWARE (OS)                           │   │   │
│  │  │   (Windows, Linux, macOS)                               │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              HARDWARE                                    │   │   │
│  │  │   (CPU, RAM, Storage, I/O)                              │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Klasifikasi Software

### 2.1 Berdasarkan Fungsi

```
KLASIFIKASI SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SYSTEM SOFTWARE                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Sistem Operasi: Windows, Linux, macOS                     │    │
│     │ • Device Drivers: Nvidia Driver, Audio Driver              │    │
│     │ • Firmware: BIOS, UEFI                                     │    │
│     │ • Utility: Disk Defragmenter, System Restore               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. APPLICATION SOFTWARE                                               │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Productivity: MS Office, Google Workspace                 │    │
│     │ • Browser: Chrome, Firefox, Edge                           │    │
│     │ • Media: VLC, Spotify, Adobe Premiere                      │    │
│     │ • Communication: Zoom, Teams, Discord                      │    │
│     │ • Games: Steam games, mobile games                         │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. PROGRAMMING SOFTWARE                                               │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • IDE: Visual Studio Code, IntelliJ, PyCharm               │    │
│     │ • Compiler: GCC, Clang                                     │    │
│     │ • Interpreter: Python, Node.js                             │    │
│     │ • Debugger: GDB, Chrome DevTools                           │    │
│     │ • Version Control: Git                                     │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. MALWARE (Software Berbahaya)                                       │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Virus: Menyebar via file yang terinfeksi                 │    │
│     │ • Worm: Menyebar sendiri via jaringan                      │    │
│     │ • Trojan: Menyamar sebagai software legit                  │    │
│     │ • Ransomware: Mengenkripsi data, minta tebusan             │    │
│     │ • Spyware: Mengintai aktivitas pengguna                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Berdasarkan Lisensi

| Jenis Lisensi | Deskripsi | Contoh |
|---------------|-----------|--------|
| **Proprietary** | Kode tertutup, berbayar | Windows, MS Office, Adobe |
| **Open Source** | Kode terbuka, gratis | Linux, Firefox, LibreOffice |
| **Freeware** | Gratis tapi kode tertutup | Zoom, Discord |
| **Shareware** | Gratis dengan fitur terbatas | WinRAR, Sublime Text |
| **Freemium** | Gratis dengan opsi premium | Spotify, Canva |

---

## 3. Sistem Operasi

### 3.1 Pengertian Sistem Operasi

```
SISTEM OPERASI - OPERATING SYSTEM (OS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Sistem Operasi adalah software yang mengelola hardware komputer       │
│  dan menyediakan layanan dasar untuk program aplikasi.                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNGSI UTAMA OS:                                                      │
│                                                                         │
│  1. MANAJEMEN PROSES                                                   │
│     ├── Menjalankan multiple program (multitasking)                   │
│     ├── Mengatur CPU time untuk setiap proses                         │
│     └── Menangani proses yang berjalan bersamaan                      │
│                                                                         │
│  2. MANAJEMEN MEMORI                                                   │
│     ├── Mengalokasikan RAM untuk program                              │
│     ├── Virtual memory (menggunakan storage sebagai RAM)              │
│     └── Proteksi memori antar proses                                  │
│                                                                         │
│  3. MANAJEMEN FILE                                                     │
│     ├── File system (NTFS, ext4, APFS)                                │
│     ├── Organisasi file dan folder                                    │
│     └── Akses kontrol (permission)                                    │
│                                                                         │
│  4. MANAJEMEN I/O                                                      │
│     ├── Mengontrol perangkat input/output                             │
│     ├── Driver management                                             │
│     └── Buffering dan caching                                         │
│                                                                         │
│  5. KEAMANAN                                                           │
│     ├── User authentication                                           │
│     ├── Access control                                                │
│     └── Firewall dan protection                                       │
│                                                                         │
│  6. USER INTERFACE                                                     │
│     ├── GUI (Graphical User Interface)                                │
│     └── CLI (Command Line Interface)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Jenis Sistem Operasi

| Kategori | Contoh OS | Use Case |
|----------|-----------|----------|
| **Desktop** | Windows, macOS, Linux | PC, Laptop |
| **Server** | Windows Server, Ubuntu Server, RHEL | Data center, hosting |
| **Mobile** | Android, iOS | Smartphone, Tablet |
| **Embedded** | FreeRTOS, VxWorks | IoT, Router, TV |
| **Real-time** | QNX, RTLinux | Industri, Otomotif |

---

## 4. Microsoft Windows

### 4.1 Sejarah dan Versi Windows

```
EVOLUSI WINDOWS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────┐                                                         │
│  │ MS-DOS    │  1981 - Command line interface                         │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 1.0│  1985 - GUI pertama                                    │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 3.1│  1992 - Popularitas meningkat                          │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 95 │  1995 - Start menu, Taskbar                            │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows XP │  2001 - Era keemasan, stabil                           │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 7  │  2009 - Penyempurnaan Vista                            │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 10 │  2015 - Windows as a Service, WSL                      │
│  └─────┬─────┘                                                         │
│        │                                                                │
│        ▼                                                                │
│  ┌───────────┐                                                         │
│  │Windows 11 │  2021 - UI modern, Android apps, TPM 2.0               │
│  └───────────┘                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Fitur Utama Windows

| Fitur | Deskripsi |
|-------|-----------|
| **Start Menu** | Akses cepat ke aplikasi dan settings |
| **Taskbar** | Menampilkan aplikasi yang berjalan |
| **File Explorer** | Manajemen file dan folder |
| **Control Panel/Settings** | Konfigurasi sistem |
| **Windows Security** | Antivirus dan firewall bawaan |
| **WSL** | Windows Subsystem for Linux |
| **Microsoft Store** | Marketplace aplikasi |

---

## 5. Linux

### 5.1 Pengertian Linux

```
LINUX - OPEN SOURCE OPERATING SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Linux adalah kernel sistem operasi open source yang dikembangkan      │
│  oleh Linus Torvalds (1991). Distribusi Linux (distro) adalah OS      │
│  lengkap yang dibangun di atas kernel Linux.                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR LINUX:                                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    USER APPLICATIONS                            │   │
│  │              (Firefox, LibreOffice, GIMP)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    DESKTOP ENVIRONMENT                          │   │
│  │              (GNOME, KDE, XFCE, Cinnamon)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    SHELL                                        │   │
│  │              (Bash, Zsh, Fish)                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    LINUX KERNEL                                 │   │
│  │              (Process, Memory, Device Management)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    HARDWARE                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Distribusi Linux Populer

| Distro | Base | Use Case | Desktop |
|--------|------|----------|---------|
| **Ubuntu** | Debian | Beginner friendly, Desktop | GNOME |
| **Linux Mint** | Ubuntu | Like Windows, Easy | Cinnamon |
| **Fedora** | RHEL | Cutting edge, Developer | GNOME |
| **Debian** | - | Stabil, Server | Various |
| **Arch Linux** | - | Advanced, DIY | None (choose) |
| **CentOS/Rocky** | RHEL | Enterprise, Server | Minimal |
| **Kali Linux** | Debian | Security, Penetration testing | XFCE |

### 5.3 Command Line Linux (Bash)

| Command | Fungsi | Contoh |
|---------|--------|--------|
| `ls` | List direktori | `ls -la` |
| `cd` | Change directory | `cd /home/user` |
| `pwd` | Print working directory | `pwd` |
| `mkdir` | Buat direktori | `mkdir folder` |
| `rm` | Hapus file | `rm file.txt` |
| `cp` | Copy file | `cp file1 file2` |
| `mv` | Move/rename | `mv old new` |
| `cat` | Tampilkan isi file | `cat file.txt` |
| `grep` | Cari teks | `grep "word" file` |
| `sudo` | Run as superuser | `sudo apt update` |

---

## 6. macOS

### 6.1 Sejarah macOS

| Versi | Tahun | Fitur Utama |
|-------|-------|-------------|
| **Mac OS X** | 2001 | Unix-based, Aqua UI |
| **OS X Lion** | 2011 | Mission Control, Launchpad |
| **OS X Mavericks** | 2013 | Free upgrade, iCloud |
| **macOS Sierra** | 2016 | Siri, Apple Pay |
| **macOS Big Sur** | 2020 | UI redesign, M1 support |
| **macOS Ventura** | 2022 | Stage Manager |
| **macOS Sonoma** | 2023 | Desktop widgets, Gaming |

### 6.2 Fitur Unik macOS

| Fitur | Deskripsi |
|-------|-----------|
| **Finder** | File manager (seperti File Explorer) |
| **Dock** | Quick access ke aplikasi |
| **Spotlight** | Search universal |
| **Time Machine** | Backup otomatis |
| **AirDrop** | Transfer file wireless ke Apple device |
| **Handoff** | Kontinuitas antar Apple device |
| **Terminal** | Command line (Unix-based) |

---

## 7. Perbandingan OS

### 7.1 Windows vs Linux vs macOS

```
PERBANDINGAN SISTEM OPERASI

┌────────────────────┬───────────────┬───────────────┬───────────────┐
│       ASPEK        │    WINDOWS    │     LINUX     │    macOS      │
├────────────────────┼───────────────┼───────────────┼───────────────┤
│ Lisensi            │ Proprietary   │ Open Source   │ Proprietary   │
│ Harga              │ Berbayar      │ Gratis        │ Gratis*       │
│ Source Code        │ Closed        │ Open          │ Closed (Unix) │
├────────────────────┼───────────────┼───────────────┼───────────────┤
│ Ease of Use        │ ★★★★☆        │ ★★★☆☆        │ ★★★★★        │
│ Customization      │ ★★★☆☆        │ ★★★★★        │ ★★☆☆☆        │
│ Gaming             │ ★★★★★        │ ★★★☆☆        │ ★★★☆☆        │
│ Development        │ ★★★★☆        │ ★★★★★        │ ★★★★★        │
│ Security           │ ★★★☆☆        │ ★★★★★        │ ★★★★☆        │
│ Server             │ ★★★☆☆        │ ★★★★★        │ ★★☆☆☆        │
├────────────────────┼───────────────┼───────────────┼───────────────┤
│ Market Share       │ ~70%          │ ~3% desktop   │ ~15%          │
│ (Desktop)          │               │ ~96% server   │               │
├────────────────────┼───────────────┼───────────────┼───────────────┤
│ Best For           │ Gaming,       │ Server, Dev,  │ Creative,     │
│                    │ Office, Most  │ Programming,  │ Design, Apple │
│                    │ software      │ Cybersecurity │ ecosystem     │
└────────────────────┴───────────────┴───────────────┴───────────────┘

* macOS gratis tapi hanya untuk hardware Apple
```

---

## 8. Proses Boot dan Instalasi OS

### 8.1 Proses Boot

```
PROSES BOOT KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. POWER ON                                                           │
│     │ Tombol power ditekan, arus listrik mengalir                     │
│     ▼                                                                   │
│  2. POST (Power-On Self-Test)                                          │
│     │ BIOS/UEFI memeriksa hardware                                    │
│     │ Beep code jika ada error                                        │
│     ▼                                                                   │
│  3. BIOS/UEFI                                                          │
│     │ Load firmware, cari bootable device                             │
│     │ Baca boot order (HDD, SSD, USB, Network)                        │
│     ▼                                                                   │
│  4. BOOTLOADER                                                         │
│     │ GRUB (Linux), Windows Boot Manager                              │
│     │ Memuat kernel OS ke RAM                                         │
│     ▼                                                                   │
│  5. KERNEL LOADING                                                     │
│     │ Kernel dimuat, inisialisasi driver                              │
│     │ Mount file system                                               │
│     ▼                                                                   │
│  6. INIT SYSTEM                                                        │
│     │ systemd (Linux), Windows Service                                │
│     │ Start background services                                       │
│     ▼                                                                   │
│  7. LOGIN SCREEN                                                       │
│     │ User authentication                                             │
│     ▼                                                                   │
│  8. DESKTOP/SHELL                                                      │
│       GUI atau command line siap digunakan                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Instalasi Sistem Operasi

| Langkah | Windows | Linux (Ubuntu) |
|---------|---------|----------------|
| 1 | Download ISO | Download ISO |
| 2 | Buat bootable USB (Rufus) | Buat bootable USB (balenaEtcher) |
| 3 | Boot dari USB | Boot dari USB |
| 4 | Pilih bahasa, keyboard | Pilih bahasa, keyboard |
| 5 | Pilih partisi | Pilih instalasi type |
| 6 | Buat user account | Buat user account |
| 7 | Tunggu instalasi | Tunggu instalasi |
| 8 | Restart, setup awal | Restart, login |

---

## 9. Virtual Machine dan Container

### 9.1 Virtual Machine

| Aspek | Deskripsi |
|-------|-----------|
| **Pengertian** | Software yang mensimulasikan komputer lengkap |
| **Hypervisor** | Software pengelola VM |
| **Type 1** | Bare-metal (VMware ESXi, Hyper-V) |
| **Type 2** | Hosted (VirtualBox, VMware Workstation) |
| **Use Case** | Testing, Development, Lab |

### 9.2 Container

| Aspek | Virtual Machine | Container |
|-------|-----------------|-----------|
| **OS** | Full OS per VM | Share host kernel |
| **Size** | GB | MB |
| **Boot Time** | Menit | Detik |
| **Isolation** | Lebih kuat | Lebih ringan |
| **Tool** | VirtualBox, VMware | Docker, Podman |

---

## 10. Rangkuman

```
RINGKASAN SOFTWARE DAN SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KLASIFIKASI SOFTWARE                                               │
│     • System Software: OS, Driver, Utility                            │
│     • Application Software: Produktivitas, Media                      │
│     • Programming Software: IDE, Compiler                             │
│                                                                         │
│  2. FUNGSI SISTEM OPERASI                                              │
│     • Manajemen: Proses, Memori, File, I/O                            │
│     • Keamanan dan User Interface                                     │
│                                                                         │
│  3. WINDOWS                                                            │
│     • OS paling populer untuk desktop                                 │
│     • Proprietary, user-friendly, gaming                              │
│                                                                         │
│  4. LINUX                                                              │
│     • Open source, gratis, customizable                               │
│     • Dominan di server (96%)                                         │
│     • Distro: Ubuntu, Fedora, Debian                                  │
│                                                                         │
│  5. macOS                                                              │
│     • Unix-based, eksklusif Apple                                     │
│     • Kreatif, design, integrasi ekosistem                           │
│                                                                         │
│  6. PROSES BOOT                                                        │
│     • POST → BIOS/UEFI → Bootloader → Kernel → Login                 │
│                                                                         │
│  7. VIRTUALISASI                                                       │
│     • VM: Full OS isolation                                           │
│     • Container: Lightweight, share kernel                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan perbedaan antara System Software dan Application Software!
   Berikan masing-masing 5 contoh.

2. Mengapa Linux sangat populer untuk server (96% market share)
   tetapi kurang populer untuk desktop (3%)?

3. Jelaskan 4 fungsi utama sistem operasi dan berikan contohnya!
```

### Latihan 2: Praktik

```
SOAL:

1. Install VirtualBox di komputer Anda, lalu install Ubuntu 
   sebagai VM. Dokumentasikan prosesnya dengan screenshot.

2. Jalankan 10 perintah Linux yang telah dipelajari di terminal
   Ubuntu dan catat hasilnya.

3. Bandingkan Task Manager (Windows) dengan System Monitor (Linux).
   Apa saja informasi yang ditampilkan?
```

---

## 12. Referensi

1. Silberschatz, A. *Operating System Concepts*. Wiley.
2. Tanenbaum, A. *Modern Operating Systems*. Pearson.
3. Linux Documentation: https://www.kernel.org/doc/
4. Microsoft Docs: https://docs.microsoft.com/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengantar Jaringan dan Internet**
- Konsep dasar jaringan komputer
- Internet dan World Wide Web
- Protokol komunikasi (TCP/IP)
