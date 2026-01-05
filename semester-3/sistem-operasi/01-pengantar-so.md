# Pengantar Sistem Operasi
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Prasyarat:** Organisasi dan Arsitektur Komputer (D)
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** sistem operasi, operating system, kernel, user interface, system calls, OS functions, OS history

---

## 1. Apa itu Sistem Operasi?

```
DEFINISI SISTEM OPERASI (OPERATING SYSTEM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SISTEM OPERASI adalah perangkat lunak yang bertindak sebagai           │
│  PERANTARA antara pengguna komputer dan hardware komputer.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                    ┌─────────────────────────┐                         │
│                    │        USER             │                         │
│                    │  (End User, Programmer) │                         │
│                    └───────────┬─────────────┘                         │
│                                │                                        │
│                                ▼                                        │
│                    ┌─────────────────────────┐                         │
│                    │     APPLICATION         │                         │
│                    │  (Browser, Games, IDE)  │                         │
│                    └───────────┬─────────────┘                         │
│                                │                                        │
│                                ▼                                        │
│              ┌─────────────────────────────────────┐                   │
│              │       OPERATING SYSTEM               │                   │
│              │  ┌─────────────────────────────────┐│                   │
│              │  │          KERNEL                 ││                   │
│              │  │  (Core of Operating System)     ││                   │
│              │  └─────────────────────────────────┘│                   │
│              │  • Process Management               │                   │
│              │  • Memory Management                │                   │
│              │  • File System                      │                   │
│              │  • I/O Management                   │                   │
│              │  • Security & Protection            │                   │
│              └────────────────┬────────────────────┘                   │
│                               │                                         │
│                               ▼                                         │
│                    ┌─────────────────────────┐                         │
│                    │       HARDWARE          │                         │
│                    │  (CPU, Memory, Disk,    │                         │
│                    │   I/O Devices)          │                         │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.1 Definisi Formal

Sistem Operasi dapat didefinisikan dari berbagai perspektif:

| Perspektif | Definisi |
|------------|----------|
| **Resource Manager** | Program yang mengelola sumber daya komputer (CPU, memori, I/O) |
| **Control Program** | Program yang mengontrol eksekusi program user dan operasi I/O |
| **Extended Machine** | Menyediakan abstraksi yang lebih mudah dari hardware yang kompleks |
| **Intermediary** | Perantara antara user/aplikasi dengan hardware |

### 1.2 Tujuan Sistem Operasi

```
TUJUAN UTAMA SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KENYAMANAN (CONVENIENCE)                                           │
│     ├── Menyediakan antarmuka yang mudah digunakan                     │
│     ├── Menyembunyikan kompleksitas hardware                           │
│     └── Memudahkan interaksi user dengan komputer                      │
│                                                                         │
│  2. EFISIENSI (EFFICIENCY)                                             │
│     ├── Mengoptimalkan penggunaan sumber daya                          │
│     ├── Memaksimalkan throughput sistem                                │
│     └── Meminimalkan waktu respons                                     │
│                                                                         │
│  3. KEMAMPUAN EVOLUSI (ABILITY TO EVOLVE)                              │
│     ├── Mudah dikembangkan dan diperbarui                              │
│     ├── Mendukung hardware dan software baru                           │
│     └── Perbaikan bug dan peningkatan keamanan                         │
│                                                                         │
│  TRADE-OFF:                                                             │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Convenience ◄══════════════════════════════════► Efficiency      │ │
│  │  (User-friendly)                                  (Performance)   │ │
│  │                                                                   │ │
│  │  Contoh:                                                          │ │
│  │  • GUI lebih convenient tapi kurang efisien dari CLI             │ │
│  │  • Multitasking convenient tapi overhead switching                │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sejarah dan Evolusi Sistem Operasi

```
EVOLUSI SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GENERASI 1 (1945-1955): VACUUM TUBES                                  │
│  ─────────────────────────────────────                                 │
│  • Tidak ada sistem operasi                                            │
│  • Pemrograman langsung ke hardware                                    │
│  • Satu program pada satu waktu                                        │
│  • Programmer berinteraksi langsung dengan mesin                       │
│                                                                         │
│  GENERASI 2 (1955-1965): TRANSISTORS & BATCH SYSTEMS                   │
│  ──────────────────────────────────────────────────                    │
│  • Batch processing system                                             │
│  • Job dikumpulkan, diproses berurutan                                 │
│  • Operator khusus menjalankan mesin                                   │
│  • Mulai ada job scheduling                                            │
│  •                                                                     │
│  │ Job 1 ├──────┤ Job 2 ├──────┤ Job 3 ├──────►                       │
│                                                                         │
│  GENERASI 3 (1965-1980): ICs & MULTIPROGRAMMING                        │
│  ──────────────────────────────────────────────                        │
│  • Integrated Circuits (IC)                                            │
│  • Multiprogramming: beberapa job di memori                            │
│  • Time-sharing: banyak user berbagi CPU                               │
│  • Spooling (Simultaneous Peripheral Operation On-Line)                │
│  •                                                                     │
│  │ CPU │ Job1 │ Job2 │ Job1 │ Job3 │ Job2 │ ... ►                     │
│                                                                         │
│  GENERASI 4 (1980-Sekarang): PERSONAL COMPUTERS                        │
│  ──────────────────────────────────────────────                        │
│  • Microprocessors                                                     │
│  • GUI (Graphical User Interface)                                      │
│  • Networking dan Distributed Systems                                  │
│  • Mobile dan Embedded Systems                                         │
│  • Cloud Computing                                                     │
│                                                                         │
│  TIMELINE OS POPULER:                                                  │
│  ──────────────────────────────────────────────────────────────────    │
│  1969 ─► UNIX (Bell Labs)                                              │
│  1981 ─► MS-DOS                                                        │
│  1984 ─► Mac OS (Apple)                                                │
│  1985 ─► Windows 1.0                                                   │
│  1991 ─► Linux (Linus Torvalds)                                        │
│  1995 ─► Windows 95                                                    │
│  2001 ─► Windows XP, Mac OS X                                          │
│  2007 ─► iOS (iPhone)                                                  │
│  2008 ─► Android                                                       │
│  2015 ─► Windows 10                                                    │
│  2021 ─► Windows 11                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Fungsi Utama Sistem Operasi

```
FUNGSI-FUNGSI SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    1. PROCESS MANAGEMENT                        │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Membuat dan menghapus proses                                 │   │
│  │  • Menjadwalkan proses (CPU scheduling)                         │   │
│  │  • Sinkronisasi antar proses                                    │   │
│  │  • Komunikasi antar proses (IPC)                                │   │
│  │  • Menangani deadlock                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    2. MEMORY MANAGEMENT                         │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Alokasi dan dealokasi memori                                 │   │
│  │  • Melacak bagian memori yang digunakan                         │   │
│  │  • Virtual memory management                                    │   │
│  │  • Paging dan segmentation                                      │   │
│  │  • Memory protection                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    3. FILE SYSTEM MANAGEMENT                    │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Membuat dan menghapus file/direktori                         │   │
│  │  • Membaca dan menulis file                                     │   │
│  │  • Mapping file ke secondary storage                            │   │
│  │  • Backup file ke stable storage                                │   │
│  │  • File permission dan access control                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    4. I/O SYSTEM MANAGEMENT                     │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Device driver management                                     │   │
│  │  • Buffering, caching, spooling                                 │   │
│  │  • I/O scheduling                                               │   │
│  │  • Interrupt handling                                           │   │
│  │  • Device abstraction                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    5. SECURITY & PROTECTION                     │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • User authentication                                          │   │
│  │  • Access control                                               │   │
│  │  • Encryption                                                   │   │
│  │  • Intrusion detection                                          │   │
│  │  • Audit logging                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Komponen Sistem Operasi

### 4.1 Kernel

```
KERNEL - INTI SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Kernel adalah bagian INTI dari sistem operasi yang:                   │
│  • Selalu berada di memori (resident)                                  │
│  • Berjalan dalam MODE PRIVILEGED (kernel mode)                        │
│  • Memiliki akses penuh ke hardware                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS-JENIS KERNEL:                                                   │
│                                                                         │
│  1. MONOLITHIC KERNEL                                                  │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │                     KERNEL SPACE                             │   │
│     │  ┌─────────────────────────────────────────────────────────┐│   │
│     │  │  Process │ Memory │ File │ Device │ Network │ Security ││   │
│     │  │  Mgmt    │ Mgmt   │ Sys  │ Driver │ Stack   │          ││   │
│     │  └─────────────────────────────────────────────────────────┘│   │
│     └─────────────────────────────────────────────────────────────┘   │
│     • Semua service dalam satu kernel space                           │
│     • Contoh: Linux, Unix, MS-DOS                                     │
│     • (+) Cepat, (-) Kurang modular, crash = system crash             │
│                                                                         │
│  2. MICROKERNEL                                                        │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │                     USER SPACE                               │   │
│     │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐              │   │
│     │  │File Sys│ │Device  │ │Network │ │ etc    │              │   │
│     │  │Server  │ │Driver  │ │ Stack  │ │        │              │   │
│     │  └────────┘ └────────┘ └────────┘ └────────┘              │   │
│     ├─────────────────────────────────────────────────────────────┤   │
│     │               KERNEL (Minimal)                              │   │
│     │        [IPC] [Basic Scheduling] [Memory]                   │   │
│     └─────────────────────────────────────────────────────────────┘   │
│     • Kernel minimal, service lain di user space                      │
│     • Contoh: Minix, QNX, L4                                          │
│     • (+) Modular, stable, (-) Overhead komunikasi                    │
│                                                                         │
│  3. HYBRID KERNEL                                                      │
│     • Kombinasi monolithic dan microkernel                            │
│     • Contoh: Windows NT, macOS (XNU)                                 │
│     • Beberapa service di kernel, beberapa di user space              │
│                                                                         │
│  4. EXOKERNEL                                                          │
│     • Kernel sangat minimal                                            │
│     • Aplikasi langsung akses hardware (dengan izin)                  │
│     • Fokus pada protection, bukan abstraction                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 User Interface

```
USER INTERFACE SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COMMAND LINE INTERFACE (CLI)                                       │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │ $ ls -la                                                    │   │
│     │ drwxr-xr-x  5 user  staff   160 Dec 14 01:00 .              │   │
│     │ -rw-r--r--  1 user  staff  1024 Dec 14 01:00 file.txt       │   │
│     │ $ cd /home/user                                             │   │
│     │ $ ./program                                                 │   │
│     └─────────────────────────────────────────────────────────────┘   │
│     • Text-based interface                                             │
│     • Shell: Bash, PowerShell, Zsh, Fish                              │
│     • (+) Powerful, scriptable, (-) Learning curve                    │
│                                                                         │
│  2. GRAPHICAL USER INTERFACE (GUI)                                     │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │ ┌──────────────────────────────────────────────────────┐    │   │
│     │ │ [File] [Edit] [View] [Help]           [_] [□] [X]   │    │   │
│     │ ├──────────────────────────────────────────────────────┤    │   │
│     │ │                                                      │    │   │
│     │ │    📁 Documents    📁 Downloads    📁 Pictures      │    │   │
│     │ │                                                      │    │   │
│     │ │    📄 file.txt     🖼️ image.jpg    🎵 music.mp3    │    │   │
│     │ │                                                      │    │   │
│     │ └──────────────────────────────────────────────────────┘    │   │
│     └─────────────────────────────────────────────────────────────┘   │
│     • Visual interface dengan windows, icons, menus, pointer          │
│     • Desktop Environment: GNOME, KDE, Windows Explorer              │
│     • (+) Intuitive, visual, (-) Resource intensive                   │
│                                                                         │
│  3. TOUCH INTERFACE                                                    │
│     • Untuk mobile dan tablet                                          │
│     • Gesture: tap, swipe, pinch                                       │
│     • Contoh: iOS, Android UI                                          │
│                                                                         │
│  4. VOICE INTERFACE                                                    │
│     • Voice commands                                                   │
│     • Contoh: Siri, Cortana, Google Assistant                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. System Calls

```
SYSTEM CALLS - INTERFACE KE KERNEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYSTEM CALL adalah interface pemrograman ke layanan OS kernel.        │
│  Ini adalah cara program user meminta layanan dari kernel.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BAGAIMANA SYSTEM CALL BEKERJA:                                        │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                         USER MODE                                  │ │
│  │  ┌─────────────────┐                                              │ │
│  │  │ User Program    │                                              │ │
│  │  │                 │                                              │ │
│  │  │ printf("Hi");   │ ──► Library call                            │ │
│  │  └────────┬────────┘                                              │ │
│  │           │                                                        │ │
│  │           ▼                                                        │ │
│  │  ┌─────────────────┐                                              │ │
│  │  │ C Library       │                                              │ │
│  │  │ (libc/glibc)    │ ──► Wrapper function                        │ │
│  │  └────────┬────────┘                                              │ │
│  │           │ TRAP/INTERRUPT                                        │ │
│  ├───────────┼───────────────────────────────────────────────────────┤ │
│  │           │         MODE SWITCH                                   │ │
│  ├───────────┼───────────────────────────────────────────────────────┤ │
│  │           ▼                                                        │ │
│  │  ┌─────────────────┐         KERNEL MODE                         │ │
│  │  │ System Call     │                                              │ │
│  │  │ Handler         │ ──► Lookup system call table                │ │
│  │  └────────┬────────┘                                              │ │
│  │           │                                                        │ │
│  │           ▼                                                        │ │
│  │  ┌─────────────────┐                                              │ │
│  │  │ Kernel Service  │ ──► write() to stdout                       │ │
│  │  │ (e.g., write)   │                                              │ │
│  │  └─────────────────┘                                              │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Kategori System Calls

```
KATEGORI SYSTEM CALLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PROCESS CONTROL                                                    │
│     ├── fork()      : Membuat proses baru                              │
│     ├── exec()      : Menjalankan program                              │
│     ├── exit()      : Mengakhiri proses                                │
│     ├── wait()      : Menunggu proses child                            │
│     ├── getpid()    : Mendapatkan process ID                           │
│     └── kill()      : Mengirim signal ke proses                        │
│                                                                         │
│  2. FILE MANAGEMENT                                                    │
│     ├── open()      : Membuka file                                     │
│     ├── close()     : Menutup file                                     │
│     ├── read()      : Membaca file                                     │
│     ├── write()     : Menulis file                                     │
│     ├── lseek()     : Mengubah posisi pointer file                     │
│     └── unlink()    : Menghapus file                                   │
│                                                                         │
│  3. DEVICE MANAGEMENT                                                  │
│     ├── ioctl()     : Device control                                   │
│     ├── read()      : Membaca dari device                              │
│     ├── write()     : Menulis ke device                                │
│     └── mmap()      : Memory-mapped device                             │
│                                                                         │
│  4. INFORMATION MAINTENANCE                                            │
│     ├── time()      : Mendapatkan waktu sistem                         │
│     ├── getuid()    : Mendapatkan user ID                              │
│     ├── alarm()     : Set timer                                        │
│     └── sysinfo()   : Informasi sistem                                 │
│                                                                         │
│  5. COMMUNICATION                                                      │
│     ├── pipe()      : Membuat pipe                                     │
│     ├── socket()    : Membuat socket                                   │
│     ├── connect()   : Koneksi ke socket                                │
│     ├── send()      : Mengirim data                                    │
│     └── recv()      : Menerima data                                    │
│                                                                         │
│  6. PROTECTION                                                         │
│     ├── chmod()     : Mengubah permission file                         │
│     ├── chown()     : Mengubah owner file                              │
│     └── umask()     : Set default permission                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh System Call

```c
/* Contoh penggunaan System Calls di C (Linux) */

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    // ========================================
    // 1. FORK - Membuat proses baru
    // ========================================
    pid_t pid = fork();
    
    if (pid < 0) {
        // Fork gagal
        perror("Fork failed");
        exit(1);
    } else if (pid == 0) {
        // Child process
        printf("Child Process: PID = %d\n", getpid());
        
        // ========================================
        // 2. EXEC - Menjalankan program lain
        // ========================================
        // execlp("ls", "ls", "-l", NULL);
        
        exit(0);
    } else {
        // Parent process
        printf("Parent Process: PID = %d, Child PID = %d\n", getpid(), pid);
        
        // ========================================
        // 3. WAIT - Menunggu child selesai
        // ========================================
        int status;
        wait(&status);
        printf("Child process finished\n");
    }
    
    // ========================================
    // 4. FILE OPERATIONS
    // ========================================
    
    // Open file (create if not exists)
    int fd = open("test.txt", O_CREAT | O_WRONLY | O_TRUNC, 0644);
    if (fd < 0) {
        perror("Open failed");
        exit(1);
    }
    
    // Write to file
    const char *message = "Hello from System Call!\n";
    ssize_t bytes_written = write(fd, message, strlen(message));
    printf("Wrote %zd bytes to file\n", bytes_written);
    
    // Close file
    close(fd);
    
    // ========================================
    // 5. READ FILE
    // ========================================
    fd = open("test.txt", O_RDONLY);
    char buffer[100];
    ssize_t bytes_read = read(fd, buffer, sizeof(buffer) - 1);
    buffer[bytes_read] = '\0';
    printf("Read from file: %s", buffer);
    close(fd);
    
    // ========================================
    // 6. UNLINK - Delete file
    // ========================================
    unlink("test.txt");
    
    return 0;
}

/*
OUTPUT:
Parent Process: PID = 12345, Child PID = 12346
Child Process: PID = 12346
Child process finished
Wrote 25 bytes to file
Read from file: Hello from System Call!
*/
```

---

## 6. Mode Operasi: User Mode vs Kernel Mode

```
DUAL MODE OPERATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU modern memiliki minimal 2 MODE OPERASI untuk proteksi:            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                       USER MODE (Ring 3)                        │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Mode bit = 1                                                 │   │
│  │  • Tidak bisa mengakses hardware langsung                       │   │
│  │  • Tidak bisa mengeksekusi privileged instructions              │   │
│  │  • Akses memori terbatas                                        │   │
│  │  • User applications berjalan di sini                           │   │
│  │                                                                 │   │
│  │  Contoh program: Browser, Word, Games, IDE                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                          │                                              │
│                          │ System Call                                  │
│                          │ (TRAP instruction)                           │
│                          ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      KERNEL MODE (Ring 0)                       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Mode bit = 0                                                 │   │
│  │  • Akses penuh ke hardware                                      │   │
│  │  • Dapat mengeksekusi semua instruksi                          │   │
│  │  • Akses penuh ke memori                                        │   │
│  │  • Kernel OS berjalan di sini                                   │   │
│  │                                                                 │   │
│  │  Contoh: Kernel code, Device drivers, Interrupt handlers       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA DUAL MODE PENTING?                                            │
│                                                                         │
│  1. PROTECTION                                                         │
│     • Mencegah user program merusak sistem                             │
│     • Satu program crash tidak merusak sistem keseluruhan              │
│                                                                         │
│  2. SECURITY                                                           │
│     • User tidak bisa bypass access control                            │
│     • Isolasi antar proses                                             │
│                                                                         │
│  3. STABILITY                                                          │
│     • Bug di user mode tidak crash kernel                              │
│     • Sistem lebih reliable                                            │
│                                                                         │
│  PRIVILEGED INSTRUCTIONS (hanya di Kernel Mode):                       │
│  • I/O instructions                                                    │
│  • Halt instruction                                                    │
│  • Turn off interrupts                                                 │
│  • Set timer                                                           │
│  • Switch mode                                                          │
│  • Access special registers                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Jenis-jenis Sistem Operasi

```
KLASIFIKASI SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN JUMLAH USER:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ SINGLE-USER           │ MULTI-USER                             │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ Satu user pada waktu  │ Banyak user bersamaan                  │   │
│  │ Contoh: MS-DOS, Win98 │ Contoh: Unix, Linux, Windows Server   │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN JUMLAH TASK:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ SINGLE-TASKING        │ MULTI-TASKING                          │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ Satu program sekali   │ Banyak program bersamaan               │   │
│  │ Contoh: MS-DOS        │ Contoh: Windows, Linux, macOS          │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN SIFAT PENGOLAHAN:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. BATCH PROCESSING                                            │   │
│  │    • Job dikumpulkan, dieksekusi berurutan                     │   │
│  │    • Tidak ada interaksi user saat eksekusi                    │   │
│  │    • Contoh: Mainframe batch jobs                              │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 2. TIME-SHARING (Multitasking)                                 │   │
│  │    • CPU time dibagi ke banyak user/proses                     │   │
│  │    • Interaktif                                                │   │
│  │    • Contoh: Unix, Linux                                       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 3. REAL-TIME                                                   │   │
│  │    • Respon dalam batas waktu tertentu (deadline)              │   │
│  │    • Hard real-time: deadline HARUS dipenuhi                   │   │
│  │    • Soft real-time: deadline USAHAKAN dipenuhi                │   │
│  │    • Contoh: Sistem kontrol pesawat, mesin industri            │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 4. DISTRIBUTED                                                 │   │
│  │    • Banyak komputer terkoneksi                                │   │
│  │    • Resource sharing                                          │   │
│  │    • Contoh: Cloud computing, Hadoop cluster                   │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 5. EMBEDDED                                                    │   │
│  │    • Untuk perangkat khusus                                    │   │
│  │    • Resource terbatas                                         │   │
│  │    • Contoh: RTOS, embedded Linux, FreeRTOS                    │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 6. MOBILE                                                      │   │
│  │    • Untuk smartphone dan tablet                               │   │
│  │    • Touch interface, power efficient                          │   │
│  │    • Contoh: Android, iOS                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Sistem Operasi Populer

```
SISTEM OPERASI POPULER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         WINDOWS                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Developer    : Microsoft                                       │   │
│  │  Kernel       : Windows NT (Hybrid)                            │   │
│  │  License      : Proprietary                                     │   │
│  │  Market Share : ~75% desktop                                    │   │
│  │  Use Cases    : Desktop, Server, Gaming                        │   │
│  │  Versions     : 10, 11, Server 2022                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          LINUX                                  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Developer    : Linus Torvalds + Community                     │   │
│  │  Kernel       : Monolithic (modular)                           │   │
│  │  License      : GPL (Open Source)                              │   │
│  │  Market Share : ~2% desktop, ~80% server, ~85% smartphone     │   │
│  │  Use Cases    : Server, Cloud, Embedded, Android               │   │
│  │  Distros      : Ubuntu, Fedora, Debian, CentOS, Arch          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          macOS                                  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Developer    : Apple                                           │   │
│  │  Kernel       : XNU (Hybrid: Mach + BSD)                       │   │
│  │  License      : Proprietary                                     │   │
│  │  Market Share : ~15% desktop                                    │   │
│  │  Use Cases    : Desktop, Development, Creative                 │   │
│  │  Versions     : Ventura, Sonoma, Sequoia                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         ANDROID                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Developer    : Google                                          │   │
│  │  Kernel       : Linux-based                                    │   │
│  │  License      : Apache + GPL (Open Source)                     │   │
│  │  Market Share : ~70% mobile                                     │   │
│  │  Use Cases    : Smartphone, Tablet, TV, Auto                   │   │
│  │  Versions     : 14 (Upside Down Cake)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                           iOS                                   │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Developer    : Apple                                           │   │
│  │  Kernel       : XNU (based on Darwin)                          │   │
│  │  License      : Proprietary                                     │   │
│  │  Market Share : ~27% mobile                                     │   │
│  │  Use Cases    : iPhone, iPad                                   │   │
│  │  Versions     : iOS 17                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan dan Studi Kasus

### Latihan 1: Konsep Dasar

```
SOAL:

1. Jelaskan perbedaan antara kernel mode dan user mode!
   Mengapa pemisahan ini penting?

2. Sebutkan 5 fungsi utama sistem operasi dan berikan
   contoh masing-masing!

3. Apa perbedaan antara monolithic kernel dan microkernel?
   Berikan contoh OS untuk masing-masing tipe!

4. Jelaskan bagaimana system call bekerja, dari aplikasi
   user hingga mendapatkan service dari kernel!

5. Mengapa GUI lebih populer untuk desktop consumer,
   tetapi CLI lebih populer untuk server?
```

### Latihan 2: Identifikasi Tipe OS

```
STUDI KASUS:

Identifikasi tipe sistem operasi yang paling cocok untuk
skenario berikut:

1. Sistem kontrol pesawat terbang yang harus merespons
   input dalam milidetik
   → Jawaban: ________________________________

2. Server web yang melayani ribuan request bersamaan
   → Jawaban: ________________________________

3. Smart watch dengan baterai kecil dan fitur terbatas
   → Jawaban: ________________________________

4. Mainframe bank yang memproses jutaan transaksi
   setiap malam
   → Jawaban: ________________________________

5. Komputer rumah untuk browsing, gaming, dan office
   → Jawaban: ________________________________
```

### Latihan 3: Praktikum System Call

```
PRAKTIKUM:

1. Di Linux/macOS terminal, jalankan:
   $ strace ls
   
   Identifikasi system calls yang digunakan!

2. Di Windows PowerShell:
   $ Get-Process
   
   Informasi apa saja yang ditampilkan?
   
3. Tulis program C sederhana yang menggunakan:
   - fork() untuk membuat child process
   - wait() untuk sinkronisasi
   - Tampilkan PID parent dan child
```

---

## 10. Rangkuman

```
RINGKASAN BAB PENGANTAR SISTEM OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING:                                                    │
│                                                                         │
│  1. DEFINISI                                                           │
│     • OS = perantara antara user dan hardware                          │
│     • OS = resource manager + control program                          │
│                                                                         │
│  2. TUJUAN                                                             │
│     • Kenyamanan (convenience)                                         │
│     • Efisiensi (efficiency)                                           │
│     • Kemampuan evolusi                                                │
│                                                                         │
│  3. FUNGSI UTAMA                                                       │
│     • Process management                                               │
│     • Memory management                                                │
│     • File system management                                           │
│     • I/O management                                                   │
│     • Security & protection                                            │
│                                                                         │
│  4. KOMPONEN                                                           │
│     • Kernel (inti OS)                                                 │
│     • User interface (CLI/GUI)                                         │
│     • System calls                                                      │
│                                                                         │
│  5. DUAL MODE                                                          │
│     • User mode: untuk aplikasi user                                   │
│     • Kernel mode: untuk kernel dengan full privilege                  │
│                                                                         │
│  6. JENIS KERNEL                                                       │
│     • Monolithic: semua di kernel (Linux)                              │
│     • Microkernel: kernel minimal (Minix)                              │
│     • Hybrid: kombinasi (Windows NT, macOS)                            │
│                                                                         │
│  7. JENIS OS                                                           │
│     • Desktop, Server, Mobile, Embedded, Real-time                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Stallings, W. (2017). *Operating Systems: Internals and Design Principles* (9th ed.). Pearson.
4. Linux Documentation Project. https://www.tldp.org/
5. Microsoft Windows Documentation. https://docs.microsoft.com/
6. Love, R. (2010). *Linux Kernel Development* (3rd ed.). Addison-Wesley.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Struktur Sistem Operasi**
- Arsitektur OS
- Layered approach
- Modular design
- Virtual machines
- OS debugging
