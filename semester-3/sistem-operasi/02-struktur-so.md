# Struktur Sistem Operasi
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** struktur OS, arsitektur, layered, modular, microkernel, virtual machine, system design

---

## 1. Arsitektur Sistem Operasi

```
OVERVIEW ARSITEKTUR SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Arsitektur OS menentukan bagaimana komponen-komponen OS               │
│  diorganisasi dan berinteraksi satu sama lain.                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FAKTOR YANG MEMPENGARUHI DESAIN:                                      │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │
│  │   PERFORMANCE   │  │  RELIABILITY    │  │   SECURITY      │        │
│  │                 │  │                 │  │                 │        │
│  │ • Kecepatan    │  │ • Stabilitas    │  │ • Isolasi       │        │
│  │ • Throughput   │  │ • Fault tolerance│  │ • Protection   │        │
│  │ • Latency      │  │ • Recovery      │  │ • Access control│        │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘        │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │
│  │  MAINTAINABILITY│  │  PORTABILITY    │  │  EXTENSIBILITY  │        │
│  │                 │  │                 │  │                 │        │
│  │ • Modular      │  │ • Platform      │  │ • New features  │        │
│  │ • Readable     │  │   independence  │  │ • Plugins       │        │
│  │ • Debuggable   │  │ • Hardware abstraction│ • Modules    │        │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PENDEKATAN ARSITEKTUR:                                                │
│                                                                         │
│  1. Simple/Monolithic Structure                                        │
│  2. Layered Approach                                                   │
│  3. Microkernel                                                        │
│  4. Modular/Loadable Kernel Modules                                   │
│  5. Hybrid                                                             │
│  6. Exokernel                                                          │
│  7. Virtual Machines                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Simple/Monolithic Structure

```
SIMPLE STRUCTURE (MS-DOS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Sistem operasi awal tidak memiliki struktur yang jelas.               │
│  Semua komponen bercampur tanpa pembagian yang baik.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MS-DOS STRUCTURE:                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    APPLICATION PROGRAM                          │   │
│  └───────────────────────────┬─────────────────────────────────────┘   │
│                              │                                          │
│  ┌───────────────────────────▼─────────────────────────────────────┐   │
│  │              RESIDENT SYSTEM PROGRAM                            │   │
│  │         (Command Interpreter, User Interface)                   │   │
│  └───────────────────────────┬─────────────────────────────────────┘   │
│                              │                                          │
│  ┌───────────────────────────▼─────────────────────────────────────┐   │
│  │                      MS-DOS DEVICE DRIVERS                      │   │
│  └───────────────────────────┬─────────────────────────────────────┘   │
│                              │                                          │
│  ┌───────────────────────────▼─────────────────────────────────────┐   │
│  │                    ROM BIOS DEVICE DRIVERS                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  • Tidak ada proteksi mode (single mode)                               │
│  • Aplikasi dapat langsung akses hardware                              │
│  • Satu program crash = sistem crash                                   │
│  • Sederhana tapi tidak aman                                           │
│                                                                         │
│  KELEMAHAN:                                                            │
│  ✗ Tidak ada memory protection                                         │
│  ✗ Tidak ada process isolation                                         │
│  ✗ Sulit untuk extend dan debug                                        │
│  ✗ Security vulnerabilities                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Monolithic Kernel Structure

```
MONOLITHIC KERNEL (UNIX/Linux)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Semua fungsi OS dalam satu kernel besar yang berjalan                 │
│  di kernel mode (privileged mode).                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TRADITIONAL UNIX STRUCTURE:                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         USER PROGRAMS                           │   │
│  │           (shells, compilers, editors, utilities)              │   │
│  └───────────────────────────┬─────────────────────────────────────┘   │
│                              │ System Calls                            │
│  ════════════════════════════╪══════════════════════════════════════   │
│                              │                                          │
│  ┌───────────────────────────▼─────────────────────────────────────┐   │
│  │                         KERNEL                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │           SYSTEM CALL INTERFACE                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐     │   │
│  │  │   FILE      │  │    PROCESS   │  │     I/O          │     │   │
│  │  │   SUBSYSTEM │  │    CONTROL   │  │     SUBSYSTEM    │     │   │
│  │  │             │  │    SUBSYSTEM │  │                  │     │   │
│  │  │ • inodes    │  │ • scheduler  │  │ • block I/O     │     │   │
│  │  │ • buffers   │  │ • memory     │  │ • char I/O      │     │   │
│  │  │ • VFS       │  │ • signals    │  │ • drivers       │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘     │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              HARDWARE CONTROL                           │   │   │
│  │  │    (Interrupt handling, dispatcher, memory management) │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│  ════════════════════════════╪══════════════════════════════════════   │
│                              │                                          │
│  ┌───────────────────────────▼─────────────────────────────────────┐   │
│  │                         HARDWARE                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                              KEKURANGAN:                   │
│  ✓ Performa tinggi                       ✗ Sulit dipelihara           │
│  ✓ Komunikasi cepat antar komponen       ✗ Bug bisa crash sistem      │
│  ✓ Direct function calls                 ✗ Sulit untuk debug          │
│                                          ✗ Kernel besar (bloated)     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Layered Approach

```
LAYERED OPERATING SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OS dibagi menjadi beberapa LAYER (lapisan).                           │
│  Setiap layer hanya berinteraksi dengan layer di bawah/atasnya.        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYERED STRUCTURE:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Layer N    │  USER INTERFACE                                   │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer N-1  │  USER PROGRAMS                                    │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer ...  │  I/O MANAGEMENT                                   │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer ...  │  DEVICE DRIVERS                                   │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer 3    │  OPERATOR-PROCESS COMMUNICATION                   │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer 2    │  MEMORY MANAGEMENT                                │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer 1    │  CPU SCHEDULING                                   │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Layer 0    │  HARDWARE                                         │   │
│  └─────────────┴───────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP:                                                              │
│  • Layer N hanya menggunakan service dari Layer N-1                   │
│  • Layer yang lebih tinggi = lebih abstrak                            │
│  • Layer yang lebih rendah = lebih dekat ke hardware                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: THE OS (by Dijkstra, 1968)                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Layer 5  │  Operator                                          │   │
│  │  Layer 4  │  User programs                                      │   │
│  │  Layer 3  │  I/O management                                     │   │
│  │  Layer 2  │  Operator-process communication                     │   │
│  │  Layer 1  │  Memory and drum management                         │   │
│  │  Layer 0  │  Processor allocation and multiprogramming          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                              KEKURANGAN:                   │
│  ✓ Modular dan terstruktur               ✗ Sulit menentukan layer     │
│  ✓ Mudah di-debug (per layer)            ✗ Overhead passing data      │
│  ✓ Mudah di-verify                       ✗ Performa lebih lambat      │
│  ✓ Information hiding                    ✗ Dependensi antar layer     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Microkernel Architecture

```
MICROKERNEL ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Kernel MINIMAL - hanya berisi fungsi paling esensial.                 │
│  Service lain berjalan di USER SPACE sebagai server processes.         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MICROKERNEL STRUCTURE:                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        USER MODE                                │   │
│  │                                                                 │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐           │   │
│  │  │ File    │  │ Network │  │ Display │  │ Process │           │   │
│  │  │ Server  │  │ Server  │  │ Server  │  │ Server  │           │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘           │   │
│  │       │            │            │            │                 │   │
│  │  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐           │   │
│  │  │ Device  │  │ Memory  │  │ User    │  │ Security│           │   │
│  │  │ Drivers │  │ Manager │  │ Apps    │  │ Server  │           │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘           │   │
│  │       │            │            │            │                 │   │
│  │       └────────────┴────────────┴────────────┘                 │   │
│  │                         │                                       │   │
│  │                         │ Message Passing (IPC)                │   │
│  │                         ▼                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ════════════════════════════════════════════════════════════════════  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                       KERNEL MODE                               │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    MICROKERNEL                           │   │   │
│  │  │                                                          │   │   │
│  │  │  • Inter-Process Communication (IPC)                     │   │   │
│  │  │  • Basic Scheduling                                      │   │   │
│  │  │  • Basic Memory Management                               │   │   │
│  │  │  • Low-level I/O                                         │   │   │
│  │  │                                                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ════════════════════════════════════════════════════════════════════  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         HARDWARE                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MICROKERNEL BERISI:                                                   │
│  • IPC (Inter-Process Communication)                                   │
│  • Basic memory address space management                               │
│  • Basic thread management/scheduling                                  │
│  • Low-level hardware abstraction                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH MICROKERNEL OS:                                                │
│  • Mach (basis macOS)                                                  │
│  • L4                                                                   │
│  • QNX (real-time OS)                                                  │
│  • MINIX 3                                                             │
│  • seL4 (formally verified)                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                              KEKURANGAN:                   │
│  ✓ Reliable (server crash ≠ system crash) ✗ Performance overhead     │
│  ✓ Secure (isolation)                    ✗ IPC latency               │
│  ✓ Extensible                            ✗ Kompleksitas komunikasi   │
│  ✓ Portable                              ✗ Debugging distributed     │
│  ✓ Easy to maintain                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.1 IPC dalam Microkernel

```
INTER-PROCESS COMMUNICATION (IPC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dalam microkernel, komunikasi antar komponen menggunakan              │
│  MESSAGE PASSING karena komponen berada di address space berbeda.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: CLIENT MEMBACA FILE                                           │
│                                                                         │
│  ┌──────────┐              ┌──────────┐              ┌──────────┐      │
│  │  Client  │              │  Kernel  │              │  File    │      │
│  │  (User   │              │  (Micro- │              │  Server  │      │
│  │   App)   │              │  kernel) │              │          │      │
│  └────┬─────┘              └────┬─────┘              └────┬─────┘      │
│       │                         │                         │            │
│       │  1. Send request        │                         │            │
│       │  ──────────────────────>│                         │            │
│       │                         │  2. Forward to server   │            │
│       │                         │ ───────────────────────>│            │
│       │                         │                         │            │
│       │                         │                    3. Process        │
│       │                         │                    request (read)    │
│       │                         │                         │            │
│       │                         │  4. Send response       │            │
│       │                         │ <───────────────────────│            │
│       │  5. Forward to client   │                         │            │
│       │ <───────────────────────│                         │            │
│       │                         │                         │            │
│       ▼                         ▼                         ▼            │
│                                                                         │
│  OVERHEAD: 2x context switch + 2x message copy                         │
│  vs Monolithic: 1x context switch (syscall)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  METODE IPC:                                                           │
│  • Synchronous message passing                                         │
│  • Asynchronous message passing                                        │
│  • Shared memory (dengan kernel support)                               │
│  • Remote Procedure Call (RPC)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Modular Kernel (Loadable Kernel Modules)

```
MODULAR KERNEL APPROACH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Kernel dapat DIMUAT dan DIHAPUS modul-modul secara dinamis            │
│  saat runtime tanpa perlu restart sistem.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LINUX LOADABLE KERNEL MODULES (LKM):                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     CORE KERNEL                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  • Scheduler                                             │   │   │
│  │  │  • Memory Manager                                        │   │   │
│  │  │  • VFS (Virtual File System)                            │   │   │
│  │  │  • Network Stack                                        │   │   │
│  │  │  • IPC                                                  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │          ┌──────────────┼──────────────┐                       │   │
│  │          │              │              │                       │   │
│  │          ▼              ▼              ▼                       │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐              │   │
│  │  │   Module    │ │   Module    │ │   Module    │  Loadable   │   │
│  │  │   (ext4)    │ │   (nvidia)  │ │   (usb)     │  at runtime │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘              │   │
│  │                                                                 │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐              │   │
│  │  │   Module    │ │   Module    │ │   Module    │              │   │
│  │  │   (wifi)    │ │   (sound)   │ │   (crypto)  │              │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘              │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LINUX KERNEL MODULAR COMMANDS:                                        │
│                                                                         │
│  $ lsmod                  # List loaded modules                        │
│  $ insmod module.ko       # Insert module                              │
│  $ rmmod module           # Remove module                              │
│  $ modprobe module        # Load module with dependencies              │
│  $ modinfo module         # Show module info                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH OUTPUT lsmod:                                                  │
│                                                                         │
│  Module                  Size  Used by                                  │
│  nvidia               27623424  469                                     │
│  nvidia_uvm            1282048  0                                       │
│  ext4                   798720  1                                       │
│  usbcore               290816  7 usbhid,xhci_hcd                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                              KEKURANGAN:                   │
│  ✓ Flexible (load/unload dinamis)        ✗ Modul berjalan di kernel   │
│  ✓ Kernel tetap compact                  ✗ Bug modul = kernel crash   │
│  ✓ Easy driver updates                   ✗ Security risk              │
│  ✓ No reboot needed                      ✗ Module compatibility       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Hybrid Kernel

```
HYBRID KERNEL ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Menggabungkan KEUNGGULAN monolithic dan microkernel.                  │
│  Beberapa service di kernel, beberapa di user space.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WINDOWS NT HYBRID ARCHITECTURE:                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     USER MODE                                   │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │              SUBSYSTEMS                                   │  │   │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │  │   │
│  │  │  │ Win32    │  │ POSIX    │  │  OS/2    │              │  │   │
│  │  │  │ Subsystem│  │ Subsystem│  │ Subsystem│              │  │   │
│  │  │  └──────────┘  └──────────┘  └──────────┘              │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ═══════════════════════════════════════════════════════════════════   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     KERNEL MODE                                 │   │
│  │                                                                 │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                EXECUTIVE                                  │  │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │  │   │
│  │  │  │   I/O   │ │ Object  │ │ Memory  │ │ Process │       │  │   │
│  │  │  │ Manager │ │ Manager │ │ Manager │ │ Manager │       │  │   │
│  │  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │  │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │  │   │
│  │  │  │ Security│ │  Cache  │ │   PnP   │ │ Power   │       │  │   │
│  │  │  │Reference│ │ Manager │ │ Manager │ │ Manager │       │  │   │
│  │  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                 │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                   KERNEL                                  │  │   │
│  │  │  (Thread scheduling, interrupt/exception handling,       │  │   │
│  │  │   multiprocessor synchronization)                        │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                 │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │        HARDWARE ABSTRACTION LAYER (HAL)                  │  │   │
│  │  │    (Hides hardware differences from the kernel)          │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ═══════════════════════════════════════════════════════════════════   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        HARDWARE                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH HYBRID KERNEL:                                                 │
│  • Windows NT/2000/XP/7/10/11                                          │
│  • macOS (XNU = Mach microkernel + BSD monolithic components)         │
│  • DragonFly BSD                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Virtual Machines

```
VIRTUAL MACHINE ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Virtual Machine menyediakan ABSTRAKSI HARDWARE yang identik           │
│  dengan hardware asli, memungkinkan banyak OS berjalan bersamaan.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPE 1 HYPERVISOR (BARE-METAL):                                       │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │    │
│  │  │     VM 1     │  │     VM 2     │  │     VM 3     │         │    │
│  │  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │         │    │
│  │  │  │ Linux  │  │  │  │ Windows│  │  │  │ FreeBSD│  │         │    │
│  │  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │         │    │
│  │  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │         │    │
│  │  │  │  Apps  │  │  │  │  Apps  │  │  │  │  Apps  │  │         │    │
│  │  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │         │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  ═════════════════════════════════════════════════════════════════     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                    HYPERVISOR (Type 1)                         │    │
│  │           (VMware ESXi, Microsoft Hyper-V, Xen)               │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  ═════════════════════════════════════════════════════════════════     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                         HARDWARE                               │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPE 2 HYPERVISOR (HOSTED):                                           │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │    │
│  │  │     VM 1     │  │     VM 2     │  │   Native     │         │    │
│  │  │  (Windows)   │  │   (Linux)    │  │    Apps      │         │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  ═════════════════════════════════════════════════════════════════     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │             HYPERVISOR (Type 2)                                │    │
│  │      (VirtualBox, VMware Workstation, Parallels)              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  ═════════════════════════════════════════════════════════════════     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                      HOST OS                                   │    │
│  │               (Windows, macOS, Linux)                         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  ═════════════════════════════════════════════════════════════════     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                        HARDWARE                                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN VIRTUAL MACHINE:                                           │
│  ✓ Isolasi antar VM (security)                                         │
│  ✓ Konsolidasi server                                                  │
│  ✓ Testing dan development                                             │
│  ✓ Legacy software support                                             │
│  ✓ Easy backup dan snapshot                                            │
│  ✓ Cloud computing foundation                                          │
│                                                                         │
│  KERUGIAN:                                                             │
│  ✗ Performance overhead                                                │
│  ✗ Resource consumption                                                │
│  ✗ Kompleksitas manajemen                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.1 Container vs Virtual Machine

```
CONTAINER vs VIRTUAL MACHINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VIRTUAL MACHINE:                     CONTAINER:                       │
│                                                                         │
│  ┌──────────┐ ┌──────────┐           ┌──────────┐ ┌──────────┐        │
│  │   App    │ │   App    │           │   App    │ │   App    │        │
│  ├──────────┤ ├──────────┤           ├──────────┤ ├──────────┤        │
│  │   Libs   │ │   Libs   │           │   Libs   │ │   Libs   │        │
│  ├──────────┤ ├──────────┤           └──────────┘ └──────────┘        │
│  │ Guest OS │ │ Guest OS │                   │            │           │
│  └──────────┘ └──────────┘           ┌───────┴────────────┴───────┐   │
│        │            │                │     CONTAINER ENGINE       │   │
│  ┌─────┴────────────┴─────┐          │      (Docker, Podman)     │   │
│  │      HYPERVISOR        │          └────────────────────────────┘   │
│  └────────────────────────┘                      │                    │
│              │                        ┌──────────┴──────────┐         │
│  ┌───────────┴───────────┐           │       HOST OS       │         │
│  │        HOST OS        │           └─────────────────────┘         │
│  └───────────────────────┘                      │                    │
│              │                        ┌──────────┴──────────┐         │
│  ┌───────────┴───────────┐           │      HARDWARE       │         │
│  │       HARDWARE        │           └─────────────────────┘         │
│  └───────────────────────┘                                            │
│                                                                         │
│  PERBANDINGAN:                                                         │
│                                                                         │
│  │ Aspek          │ Virtual Machine     │ Container          │        │
│  ├────────────────┼─────────────────────┼────────────────────┤        │
│  │ Isolation      │ Full OS isolation   │ Process isolation  │        │
│  │ Size           │ GB                  │ MB                 │        │
│  │ Boot time      │ Minutes             │ Seconds            │        │
│  │ Performance    │ Overhead            │ Near-native        │        │
│  │ OS support     │ Any OS              │ Same kernel        │        │
│  │ Security       │ Stronger            │ Weaker             │        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Perbandingan Arsitektur

```
COMPARISON OF OS ARCHITECTURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────┬──────────┬──────────┬──────────┬──────────┐          │
│  │   Aspect    │Monolithic│ Layered  │Microkernel│  Hybrid  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Performance  │   High   │  Medium  │   Lower  │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Reliability  │   Lower  │  Medium  │   High   │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Security     │   Lower  │  Higher  │   High   │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Extensibility│  Harder  │  Easier  │   Easy   │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Debugging    │  Harder  │  Easier  │   Easy   │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Code size    │   Large  │  Medium  │   Small  │  Medium  │          │
│  ├─────────────┼──────────┼──────────┼──────────┼──────────┤          │
│  │Example      │  Linux   │   THE    │  MINIX   │ Windows  │          │
│  └─────────────┴──────────┴──────────┴──────────┴──────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KERNEL SIZE COMPARISON:                                               │
│                                                                         │
│  Monolithic   │████████████████████████████████████████│  Large        │
│  Hybrid       │██████████████████████████│              Medium        │
│  Microkernel  │████████│                                Small         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Konsep Struktur

```
SOAL:

1. Jelaskan perbedaan antara monolithic kernel dan microkernel
   dari segi:
   a. Komponen di kernel space
   b. Performance
   c. Reliability
   d. Contoh OS

2. Mengapa Windows menggunakan hybrid kernel?
   Apa keuntungannya?

3. Apa yang dimaksud dengan Loadable Kernel Module?
   Berikan contoh penggunaannya di Linux!

4. Bandingkan Type 1 dan Type 2 Hypervisor!
   Mana yang lebih efisien dan mengapa?

5. Mengapa container lebih ringan dibanding VM?
   Kapan sebaiknya menggunakan VM dan kapan container?
```

### Latihan 2: Analisis

```
STUDI KASUS:

Untuk skenario berikut, tentukan arsitektur OS yang paling cocok:

1. Sistem untuk pesawat terbang yang membutuhkan
   reliability maksimal
   → Arsitektur: _______________
   → Alasan: _______________

2. Server cloud yang perlu menjalankan banyak tenant
   → Arsitektur: _______________
   → Alasan: _______________

3. Smartphone dengan keterbatasan resource
   → Arsitektur: _______________
   → Alasan: _______________

4. Sistem development yang perlu testing berbagai OS
   → Arsitektur: _______________
   → Alasan: _______________
```

---

## 10. Rangkuman

```
RINGKASAN STRUKTUR SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARSITEKTUR UTAMA:                                                     │
│                                                                         │
│  1. MONOLITHIC                                                         │
│     • Semua di kernel                                                  │
│     • Performa tinggi, maintainability rendah                          │
│     • Contoh: Linux, Unix                                              │
│                                                                         │
│  2. LAYERED                                                            │
│     • Dibagi per layer                                                 │
│     • Modular, tapi overhead                                           │
│     • Contoh: THE (Dijkstra)                                           │
│                                                                         │
│  3. MICROKERNEL                                                        │
│     • Kernel minimal                                                   │
│     • Reliable, secure, tapi overhead IPC                              │
│     • Contoh: Minix, QNX, L4                                           │
│                                                                         │
│  4. MODULAR                                                            │
│     • Load/unload module runtime                                       │
│     • Flexible                                                         │
│     • Contoh: Linux (LKM)                                              │
│                                                                         │
│  5. HYBRID                                                             │
│     • Kombinasi monolithic + microkernel                               │
│     • Balance performance dan reliability                              │
│     • Contoh: Windows NT, macOS                                        │
│                                                                         │
│  6. VIRTUAL MACHINE                                                    │
│     • Abstraksi hardware                                               │
│     • Multiple OS bersamaan                                            │
│     • Type 1 (bare-metal), Type 2 (hosted)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Arpaci-Dusseau, R.H., & Arpaci-Dusseau, A.C. (2018). *Operating Systems: Three Easy Pieces*. Arpaci-Dusseau Books.
4. Linux Kernel Documentation. https://www.kernel.org/doc/
5. Microsoft Windows Kernel Architecture. https://docs.microsoft.com/

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Manajemen Proses**
- Konsep proses
- Process Control Block (PCB)
- State transitions
- Process creation dan termination
- Inter-process communication
