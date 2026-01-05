# Manajemen Proses
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** proses, process, PCB, process state, context switch, fork, exec, IPC, scheduling

---

## 1. Konsep Proses

```
DEFINISI PROSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES adalah PROGRAM YANG SEDANG DIEKSEKUSI.                         │
│                                                                         │
│  Program = file statis di disk (passive entity)                        │
│  Proses = program dalam eksekusi di memori (active entity)             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROGRAM vs PROSES:                                                    │
│                                                                         │
│  ┌──────────────────────┐       ┌──────────────────────────────────┐  │
│  │       PROGRAM        │       │            PROSES                │  │
│  ├──────────────────────┤       ├──────────────────────────────────┤  │
│  │ • File di disk       │  ──►  │ • Dalam memori                   │  │
│  │ • Passive            │  EXEC │ • Active                         │  │
│  │ • Instruksi statis   │       │ • Instruksi + data + state       │  │
│  │ • Tidak punya state  │       │ • Punya state (running, etc)     │  │
│  │                      │       │ • Punya resources (CPU, memory)  │  │
│  └──────────────────────┘       └──────────────────────────────────┘  │
│                                                                         │
│  Satu program dapat memiliki BANYAK PROSES:                            │
│  Contoh: Buka Chrome 3x = 3 proses terpisah                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROSES TERDIRI DARI:                                                  │
│                                                                         │
│  1. Program Code (Text Section)                                        │
│  2. Data Section (global variables)                                    │
│  3. Heap (dynamically allocated memory)                                │
│  4. Stack (temporary data: function parameters, return addresses)     │
│  5. Current Activity (program counter, registers)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.1 Layout Memori Proses

```
MEMORY LAYOUT OF A PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HIGH ADDRESS                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         STACK                                   │   │
│  │  ┌──────────────────────────────────────────────────────────┐ │   │
│  │  │ • Local variables                                        │ │   │
│  │  │ • Function parameters                                    │ │   │
│  │  │ • Return addresses                                       │ │   │
│  │  │ • Saved registers                                        │ │   │
│  │  └──────────────────────────────────────────────────────────┘ │   │
│  │                           │                                     │   │
│  │                           ▼ (grows downward)                    │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │                     (free space)                                │   │
│  │                                                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                           ▲ (grows upward)                      │   │
│  │                           │                                     │   │
│  │                         HEAP                                    │   │
│  │  ┌──────────────────────────────────────────────────────────┐ │   │
│  │  │ • Dynamically allocated memory                           │ │   │
│  │  │ • malloc(), new, etc.                                    │ │   │
│  │  └──────────────────────────────────────────────────────────┘ │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                    BSS (Uninitialized Data)                     │   │
│  │  ┌──────────────────────────────────────────────────────────┐ │   │
│  │  │ • Uninitialized global/static variables                  │ │   │
│  │  │ • int count; (no initial value)                          │ │   │
│  │  └──────────────────────────────────────────────────────────┘ │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                    DATA (Initialized Data)                      │   │
│  │  ┌──────────────────────────────────────────────────────────┐ │   │
│  │  │ • Initialized global/static variables                    │ │   │
│  │  │ • int counter = 10;                                      │ │   │
│  │  └──────────────────────────────────────────────────────────┘ │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                        TEXT (Code)                              │   │
│  │  ┌──────────────────────────────────────────────────────────┐ │   │
│  │  │ • Executable instructions                                │ │   │
│  │  │ • Read-only                                              │ │   │
│  │  │ • Shareable between processes                            │ │   │
│  │  └──────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  LOW ADDRESS                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Process State (Status Proses)

```
PROCESS STATE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses berpindah antar STATE selama eksekusi:                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                              admitted                                   │
│                  ┌──────────────────────────┐                          │
│                  │                          ▼                          │
│              ┌───────┐              ┌──────────────┐                   │
│              │  NEW  │              │    READY     │◄────────┐        │
│              └───────┘              └──────┬───────┘         │        │
│                                            │                 │        │
│                             scheduler ─────┘                 │        │
│                             dispatch                         │        │
│                                            │                 │        │
│                                            ▼                 │        │
│                                    ┌──────────────┐          │        │
│                                    │   RUNNING    │          │        │
│                                    └──────┬───────┘          │        │
│                                           │                  │        │
│                      ┌────────────────────┼──────────────────┤        │
│                      │                    │                  │        │
│           I/O or     │     interrupt      │       exit       │        │
│           event wait │                    │                  │        │
│                      ▼                    ▼                  │        │
│              ┌──────────────┐     ┌──────────────┐          │        │
│              │   WAITING    │     │  TERMINATED  │   I/O or │        │
│              │  (Blocked)   │     └──────────────┘   event  │        │
│              └──────┬───────┘                        complete│        │
│                     │                                        │        │
│                     └────────────────────────────────────────┘        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STATE DESCRIPTIONS:                                                   │
│                                                                         │
│  ┌──────────────┬────────────────────────────────────────────────────┐ │
│  │    STATE     │                 DESCRIPTION                        │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │    NEW       │ Proses sedang dibuat                               │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │    READY     │ Proses siap dieksekusi, menunggu CPU               │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │   RUNNING    │ Instruksi proses sedang dieksekusi                │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │   WAITING    │ Proses menunggu event (I/O, signal)               │ │
│  │   (Blocked)  │                                                    │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │  TERMINATED  │ Proses selesai eksekusi                           │ │
│  └──────────────┴────────────────────────────────────────────────────┘ │
│                                                                         │
│  CATATAN:                                                              │
│  • Hanya SATU proses RUNNING per CPU core                              │
│  • Banyak proses bisa dalam state READY atau WAITING                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Extended Process States

```
EXTENDED PROCESS STATES (Linux)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Linux memiliki state tambahan:                                        │
│                                                                         │
│  ┌────────────────┬──────────────────────────────────────────────────┐ │
│  │     STATE      │               KETERANGAN                         │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ TASK_RUNNING   │ Ready atau sedang running                        │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ TASK_INTERRUPTIBLE │ Waiting, bisa di-interrupt oleh signal      │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ TASK_UNINTERRUPTIBLE │ Waiting, TIDAK bisa di-interrupt          │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ TASK_STOPPED   │ Dihentikan (SIGSTOP, debugging)                 │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ TASK_TRACED    │ Sedang di-trace (debugging)                     │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ EXIT_ZOMBIE    │ Terminated tapi belum di-wait() parent          │ │
│  ├────────────────┼──────────────────────────────────────────────────┤ │
│  │ EXIT_DEAD      │ Final state, akan dihapus                       │ │
│  └────────────────┴──────────────────────────────────────────────────┘ │
│                                                                         │
│  Lihat dengan: ps aux atau cat /proc/[pid]/status                      │
│                                                                         │
│  STAT codes di ps:                                                     │
│  R = Running, S = Sleeping, D = Disk sleep, T = Stopped, Z = Zombie   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Process Control Block (PCB)

```
PROCESS CONTROL BLOCK (PCB)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PCB adalah STRUKTUR DATA yang menyimpan semua informasi               │
│  tentang sebuah proses. Disimpan di KERNEL SPACE.                      │
│                                                                         │
│  Dikenal juga sebagai: Task Control Block (TCB)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR PCB:                                                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    PROCESS CONTROL BLOCK                        │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ PROCESS IDENTIFICATION                                   │   │   │
│  │  │ • Process ID (PID)                                       │   │   │
│  │  │ • Parent Process ID (PPID)                               │   │   │
│  │  │ • User ID, Group ID                                      │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ PROCESS STATE                                            │   │   │
│  │  │ • Current state (new, ready, running, waiting, etc.)    │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ CPU SCHEDULING INFO                                      │   │   │
│  │  │ • Priority                                               │   │   │
│  │  │ • Scheduling queue pointers                              │   │   │
│  │  │ • Other scheduling parameters                            │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ CPU REGISTERS (Context)                                  │   │   │
│  │  │ • Program Counter (PC)                                   │   │   │
│  │  │ • Stack Pointer (SP)                                     │   │   │
│  │  │ • General Purpose Registers                              │   │   │
│  │  │ • Status/Flag Registers                                  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ MEMORY MANAGEMENT INFO                                   │   │   │
│  │  │ • Base and limit registers                               │   │   │
│  │  │ • Page table / Segment table                             │   │   │
│  │  │ • Memory limits                                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ I/O STATUS INFO                                          │   │   │
│  │  │ • List of open files                                     │   │   │
│  │  │ • I/O devices allocated                                  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ ACCOUNTING INFO                                          │   │   │
│  │  │ • CPU time used                                          │   │   │
│  │  │ • Time limits                                            │   │   │
│  │  │ • Process numbers                                        │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Linux task_struct

```c
/* Simplified Linux task_struct (kernel/include/linux/sched.h) */

struct task_struct {
    /* Process state */
    volatile long state;           /* -1 unrunnable, 0 runnable, >0 stopped */
    
    /* Process identification */
    pid_t pid;                     /* Process ID */
    pid_t tgid;                    /* Thread Group ID */
    
    /* Process hierarchy */
    struct task_struct *parent;    /* Parent process */
    struct list_head children;     /* List of children */
    struct list_head sibling;      /* Linkage in parent's children list */
    
    /* Scheduling info */
    int prio;                      /* Dynamic priority */
    int static_prio;               /* Static priority */
    int normal_prio;               /* Normal priority */
    unsigned int rt_priority;      /* Real-time priority */
    const struct sched_class *sched_class;
    
    /* CPU time */
    u64 utime;                     /* User mode time */
    u64 stime;                     /* System mode time */
    
    /* Memory management */
    struct mm_struct *mm;          /* Memory descriptor */
    struct mm_struct *active_mm;   /* Active memory descriptor */
    
    /* File system */
    struct fs_struct *fs;          /* Filesystem info */
    struct files_struct *files;    /* Open files */
    
    /* Signal handling */
    struct signal_struct *signal;
    struct sighand_struct *sighand;
    
    /* Credentials */
    const struct cred *cred;       /* Real credentials */
    
    /* Context */
    struct thread_struct thread;   /* CPU-specific context */
    
    /* ... and much more ... */
};
```

---

## 4. Context Switch

```
CONTEXT SWITCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Context Switch adalah proses MENYIMPAN state proses current           │
│  dan MEMUAT state proses lain untuk dieksekusi.                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROSES CONTEXT SWITCH:                                                │
│                                                                         │
│       Process P0                    OS                   Process P1    │
│                                                                         │
│   ┌──────────────┐                                    idle            │
│   │  executing   │                                      │              │
│   │              │                                      │              │
│   └──────┬───────┘                                      │              │
│          │ interrupt or                                 │              │
│          │ system call                                  │              │
│          ▼                                              │              │
│   ┌────────────────────────────────────────────────┐   │              │
│   │           save state into PCB0                  │   │              │
│   └────────────────────────────────────────────────┘   │              │
│                         │                               │              │
│                         ▼                               │              │
│   ┌────────────────────────────────────────────────┐   │              │
│   │         reload state from PCB1                  │   │              │
│   └────────────────────────────────────────────────┘   │              │
│                         │                               │              │
│          idle           │                               ▼              │
│            │            │                        ┌──────────────┐     │
│            │            │                        │  executing   │     │
│            │            │                        │              │     │
│            │            │                        └──────┬───────┘     │
│            │            │               interrupt or    │              │
│            │            │               system call     │              │
│            │            │                               ▼              │
│            │  ┌─────────────────────────────────────────────────┐     │
│            │  │             save state into PCB1                 │     │
│            │  └─────────────────────────────────────────────────┘     │
│            │                          │                               │
│            │                          ▼                               │
│            │  ┌─────────────────────────────────────────────────┐     │
│            │  │            reload state from PCB0                │     │
│            │  └─────────────────────────────────────────────────┘     │
│            │                          │                               │
│            ▼                          │                     idle      │
│   ┌──────────────┐                    │                       │       │
│   │  executing   │◄───────────────────┘                       │       │
│   └──────────────┘                                            │       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTEXT SWITCH OVERHEAD:                                              │
│  • Waktu untuk save/restore registers                                  │
│  • TLB flush (memory management)                                       │
│  • Cache invalidation                                                  │
│  • Pipeline flush                                                      │
│                                                                         │
│  Typical: 1-1000 microseconds tergantung hardware                     │
│                                                                         │
│  KAPAN CONTEXT SWITCH TERJADI:                                         │
│  • Time slice habis (preemption)                                       │
│  • Proses melakukan I/O (blocking)                                    │
│  • Proses selesai (termination)                                       │
│  • Higher priority process ready                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Process Creation

```
PROCESS CREATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses dapat MEMBUAT proses baru (child process).                     │
│  Proses pembuat = Parent, Proses baru = Child                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROCESS TREE (Hierarchy):                                             │
│                                                                         │
│                     ┌─────────────┐                                    │
│                     │   init      │ PID = 1 (atau systemd)             │
│                     │  (root)     │                                    │
│                     └──────┬──────┘                                    │
│              ┌─────────────┼─────────────┐                             │
│              │             │             │                             │
│              ▼             ▼             ▼                             │
│         ┌────────┐    ┌────────┐    ┌────────┐                        │
│         │ login  │    │ kthreadd│    │ sshd   │                        │
│         └───┬────┘    └───┬────┘    └───┬────┘                        │
│             │             │             │                             │
│             ▼             ▼             ▼                             │
│         ┌────────┐    ┌────────┐    ┌────────┐                        │
│         │  bash  │    │ kworker│    │  ssh   │                        │
│         └───┬────┘    └────────┘    └───┬────┘                        │
│             │                           │                             │
│       ┌─────┴─────┐                     ▼                             │
│       ▼           ▼                 ┌────────┐                        │
│   ┌────────┐  ┌────────┐           │  bash  │                        │
│   │   vi   │  │   ls   │           └────────┘                        │
│   └────────┘  └────────┘                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNIX: fork() + exec()                                                 │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                        fork()                                      │ │
│  │                                                                    │ │
│  │  Membuat COPY proses parent.                                       │ │
│  │  Child memiliki copy dari address space parent.                   │ │
│  │                                                                    │ │
│  │  Return value:                                                    │ │
│  │  • Parent: mendapat child PID                                     │ │
│  │  • Child: mendapat 0                                              │ │
│  │  • Error: -1                                                      │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                        exec()                                      │ │
│  │                                                                    │ │
│  │  MENGGANTI address space proses dengan program baru.              │ │
│  │  Process ID tetap sama.                                           │ │
│  │                                                                    │ │
│  │  Variants: execl, execv, execle, execve, execlp, execvp          │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Contoh fork() dan exec()

```c
/* Contoh fork() dan exec() di C */

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    pid_t pid;
    int status;
    
    printf("Parent process (PID: %d)\n", getpid());
    
    /* ==========================================
       fork() - Create child process
       ========================================== */
    pid = fork();
    
    if (pid < 0) {
        /* Fork failed */
        fprintf(stderr, "Fork failed!\n");
        exit(1);
    }
    else if (pid == 0) {
        /* ==========================================
           CHILD PROCESS
           ========================================== */
        printf("Child process (PID: %d, Parent PID: %d)\n", 
               getpid(), getppid());
        
        /* exec() - Replace with new program */
        printf("Child: About to exec 'ls -l'\n");
        
        execlp("ls", "ls", "-l", NULL);
        
        /* If exec() succeeds, this line never executes */
        fprintf(stderr, "Exec failed!\n");
        exit(1);
    }
    else {
        /* ==========================================
           PARENT PROCESS
           ========================================== */
        printf("Parent: Created child with PID %d\n", pid);
        
        /* Wait for child to finish */
        wait(&status);
        
        if (WIFEXITED(status)) {
            printf("Parent: Child exited with status %d\n", 
                   WEXITSTATUS(status));
        }
        
        printf("Parent: Continuing...\n");
    }
    
    return 0;
}

/*
OUTPUT:
Parent process (PID: 12345)
Parent: Created child with PID 12346
Child process (PID: 12346, Parent PID: 12345)
Child: About to exec 'ls -l'
total 8
-rwxr-xr-x 1 user group 8192 Dec 14 02:00 a.out
-rw-r--r-- 1 user group  500 Dec 14 02:00 fork_example.c
Parent: Child exited with status 0
Parent: Continuing...
*/
```

### 5.2 Fork Behavior

```
FORK BEHAVIOR DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BEFORE fork():                                                        │
│                                                                         │
│  ┌─────────────────────────────────────┐                               │
│  │          PARENT PROCESS             │                               │
│  │  PID: 1000                          │                               │
│  │  ┌───────────────────────────────┐  │                               │
│  │  │ int x = 5;                    │  │                               │
│  │  │ pid = fork(); ◄──── HERE      │  │                               │
│  │  └───────────────────────────────┘  │                               │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  AFTER fork():                                                         │
│                                                                         │
│  ┌─────────────────────────────────────┐  ┌────────────────────────────┐│
│  │          PARENT PROCESS             │  │      CHILD PROCESS        ││
│  │  PID: 1000                          │  │  PID: 1001                 ││
│  │  ┌───────────────────────────────┐  │  │  ┌──────────────────────┐ ││
│  │  │ int x = 5;                    │  │  │  │ int x = 5;           │ ││
│  │  │ pid = 1001; ◄── child PID     │  │  │  │ pid = 0; ◄── zero    │ ││
│  │  └───────────────────────────────┘  │  │  └──────────────────────┘ ││
│  │                                     │  │                           ││
│  │  • Continues execution              │  │  • Continues execution    ││
│  │  • Has own memory space            │  │  • Copy of parent memory  ││
│  │  • Original file descriptors       │  │  • Copied file descriptors││
│  └─────────────────────────────────────┘  └────────────────────────────┘│
│                                                                         │
│  COPY-ON-WRITE (COW):                                                  │
│  Parent dan child SHARE memory pages sampai salah satu MENULIS.       │
│  Saat menulis, page di-COPY untuk proses yang menulis.                │
│  → Efisien, menghindari copy yang tidak perlu.                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Process Termination

```
PROCESS TERMINATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses dapat berakhir dengan berbagai cara:                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NORMAL TERMINATION:                                                   │
│  • exit() system call                                                  │
│  • return dari main()                                                  │
│  • Selesai mengeksekusi instruksi terakhir                            │
│                                                                         │
│  ABNORMAL TERMINATION:                                                 │
│  • abort() - self-termination                                          │
│  • Signal dari proses lain (kill)                                     │
│  • Exception (divide by zero, segfault, etc.)                         │
│  • Parent termination (orphan handling)                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ZOMBIE PROCESS:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  Zombie adalah proses yang sudah TERMINATED tapi                  │ │
│  │  entry-nya masih ada di process table.                            │ │
│  │                                                                    │ │
│  │  Penyebab: Parent belum memanggil wait() untuk mengambil          │ │
│  │            exit status child.                                     │ │
│  │                                                                    │ │
│  │  ┌────────────┐     ┌────────────┐     ┌────────────┐            │ │
│  │  │   Child    │────►│   Child    │────►│   Zombie   │            │ │
│  │  │  Running   │     │ Terminated │     │ (waiting   │            │ │
│  │  │            │     │            │     │  wait())   │            │ │
│  │  └────────────┘     └────────────┘     └────────────┘            │ │
│  │                                              │                    │ │
│  │                                              ▼ Parent calls wait()│ │
│  │                                        ┌────────────┐            │ │
│  │                                        │  Removed   │            │ │
│  │                                        │ from table │            │ │
│  │                                        └────────────┘            │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ORPHAN PROCESS:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  Orphan adalah child process yang PARENT-nya sudah terminated.    │ │
│  │                                                                    │ │
│  │  • Orphan di-adopt oleh init (PID 1) atau systemd                │ │
│  │  • init akan memanggil wait() untuk orphan yang terminated       │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Inter-Process Communication (IPC)

```
INTER-PROCESS COMMUNICATION (IPC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses perlu BERKOMUNIKASI untuk koordinasi dan berbagi data.         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MODEL IPC:                                                            │
│                                                                         │
│  1. SHARED MEMORY                      2. MESSAGE PASSING               │
│                                                                         │
│  ┌─────────────────────────────┐      ┌─────────────────────────────┐  │
│  │      Process A              │      │      Process A              │  │
│  │  ┌─────────────────────┐   │      │                             │  │
│  │  │    User Space       │   │      │         send(msg)           │  │
│  │  └──────────┬──────────┘   │      │             │               │  │
│  │             │              │      │             ▼               │  │
│  │             ▼              │      │      ┌───────────┐          │  │
│  │  ┌─────────────────────────┼──┐   │      │  Kernel   │          │  │
│  │  │    SHARED MEMORY        │  │   │      │  (Message │          │  │
│  │  │    REGION               │  │   │      │   Queue)  │          │  │
│  │  │                         │  │   │      └─────┬─────┘          │  │
│  │  └─────────────────────────┼──┘   │            │               │  │
│  │             │              │      │            ▼               │  │
│  │             ▼              │      │       receive()            │  │
│  │  ┌──────────┴──────────┐   │      │                             │  │
│  │  │    User Space       │   │      │      Process B              │  │
│  │  └─────────────────────┘   │      │                             │  │
│  │      Process B              │      └─────────────────────────────┘  │
│  └─────────────────────────────┘                                       │
│                                                                         │
│  (+) Cepat (no kernel copy)          (+) Lebih mudah digunakan         │
│  (+) Efisien untuk data besar        (+) Synchronization built-in      │
│  (-) Sinkronisasi manual             (-) Overhead copying ke kernel   │
│  (-) Kompleks untuk banyak proses    (-) Lambat untuk data besar      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEKANISME IPC:                                                        │
│                                                                         │
│  1. Pipes (unnamed)        │  Komunikasi parent-child                  │
│  2. Named Pipes (FIFO)     │  Komunikasi antar proses via filesystem  │
│  3. Message Queues         │  Antrian pesan dengan prioritas          │
│  4. Shared Memory          │  Memori yang di-share                    │
│  5. Semaphores             │  Sinkronisasi (bukan data transfer)      │
│  6. Sockets                │  Komunikasi network atau lokal           │
│  7. Signals                │  Notifikasi event                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.1 Pipes

```c
/* Contoh Pipe - Parent-Child Communication */

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main() {
    int pipefd[2];  /* pipefd[0] = read end, pipefd[1] = write end */
    pid_t pid;
    char buffer[100];
    
    /* Create pipe BEFORE fork */
    if (pipe(pipefd) == -1) {
        perror("pipe");
        exit(1);
    }
    
    pid = fork();
    
    if (pid == 0) {
        /* CHILD - reads from pipe */
        close(pipefd[1]);  /* Close unused write end */
        
        read(pipefd[0], buffer, sizeof(buffer));
        printf("Child received: %s\n", buffer);
        
        close(pipefd[0]);
        exit(0);
    } else {
        /* PARENT - writes to pipe */
        close(pipefd[0]);  /* Close unused read end */
        
        const char *message = "Hello from parent!";
        write(pipefd[1], message, strlen(message) + 1);
        printf("Parent sent: %s\n", message);
        
        close(pipefd[1]);
        wait(NULL);
    }
    
    return 0;
}

/*
PIPE VISUALIZATION:

   Parent                                   Child
┌─────────────┐                       ┌─────────────┐
│  write()    │                       │   read()    │
└──────┬──────┘                       └──────▲──────┘
       │                                     │
       │         ┌───────────────┐          │
       └────────►│     PIPE      ├──────────┘
                 │   (Kernel)    │
                 └───────────────┘
*/
```

---

## 8. Process Scheduling Queues

```
PROCESS SCHEDULING QUEUES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OS menggunakan QUEUE untuk mengelola proses:                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. JOB QUEUE                                                          │
│     Semua proses dalam sistem                                          │
│                                                                         │
│  2. READY QUEUE                                                        │
│     Proses di memori yang siap dieksekusi                              │
│                                                                         │
│  3. DEVICE QUEUES                                                      │
│     Proses menunggu I/O device tertentu                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  QUEUING DIAGRAM:                                                      │
│                                                                         │
│        ┌─────────────────────────────────────────────────────────┐     │
│        │                                                         │     │
│        ▼                                                         │     │
│   ┌──────────┐        ┌───────┐        ┌──────────────┐         │     │
│   │  Ready   │───────►│  CPU  │───────►│ I/O request  │─────────┤     │
│   │  Queue   │        └───────┘        └──────┬───────┘         │     │
│   └──────────┘                                │                 │     │
│        ▲                                      ▼                 │     │
│        │                               ┌──────────┐             │     │
│        │                               │   I/O    │             │     │
│        │                               │  Queue   │             │     │
│        │                               └────┬─────┘             │     │
│        │                                    │                   │     │
│        │       I/O completion               │                   │     │
│        └────────────────────────────────────┘                   │     │
│                                                                 │     │
│        ┌────────────────────────────────────────────────────────┘     │
│        │                                                              │
│        │  Time slice expired                                          │
│        │  Child terminates                                            │
│        │  Interrupt occurs                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Konsep Proses

```
SOAL:

1. Jelaskan perbedaan antara program dan proses!
   Berikan contoh konkret!

2. Gambarkan dan jelaskan layout memori sebuah proses!
   Bagian mana yang shared dan mana yang unik per proses?

3. Jelaskan semua state dalam diagram state proses!
   Kapan transisi dari satu state ke state lain terjadi?

4. Apa isi dari Process Control Block (PCB)?
   Mengapa informasi ini penting?

5. Apa yang terjadi saat context switch?
   Mengapa context switch mahal (overhead)?
```

### Latihan 2: Praktikum

```c
/* Praktikum: Analisis output program berikut */

#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int x = 1;
    
    if (fork() == 0) {
        x++;
        printf("Child: x = %d\n", x);
    } else {
        wait(NULL);
        printf("Parent: x = %d\n", x);
    }
    
    return 0;
}

/*
PERTANYAAN:
1. Berapa output x di child?
2. Berapa output x di parent?
3. Mengapa berbeda / sama?
4. Bagaimana jika tidak ada wait()?
*/
```

---

## 10. Rangkuman

```
RINGKASAN MANAJEMEN PROSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP UTAMA:                                                         │
│                                                                         │
│  1. PROSES = Program dalam eksekusi                                    │
│     • Text, Data, Heap, Stack                                          │
│     • State: New, Ready, Running, Waiting, Terminated                 │
│                                                                         │
│  2. PCB menyimpan semua info proses                                    │
│     • PID, state, CPU registers, memory info, I/O status              │
│                                                                         │
│  3. CONTEXT SWITCH                                                     │
│     • Save state proses lama, load state proses baru                  │
│     • Overhead: register save/load, TLB flush, cache                  │
│                                                                         │
│  4. PROCESS CREATION (UNIX)                                            │
│     • fork() = copy proses parent                                      │
│     • exec() = replace dengan program baru                             │
│                                                                         │
│  5. PROCESS TERMINATION                                                │
│     • exit(), abort(), signal                                          │
│     • Zombie: terminated tapi belum wait()                            │
│     • Orphan: parent terminated                                        │
│                                                                         │
│  6. IPC                                                                │
│     • Shared Memory: cepat, manual sync                               │
│     • Message Passing: built-in sync, overhead                        │
│     • Pipes, Sockets, Message Queues, Signals                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 3.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson. Chapter 2.
3. Stevens, W.R., & Rago, S.A. (2013). *Advanced Programming in the UNIX Environment* (3rd ed.). Addison-Wesley.
4. Linux man pages: fork(2), exec(3), wait(2), pipe(2)

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Thread dan Multithreading**
- Konsep thread
- User threads vs Kernel threads
- Multithreading models
- Thread libraries (Pthreads)
- Threading issues
