# File System
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Advanced
**Keywords:** file system, directory, inode, allocation, FAT, NTFS, ext4, disk scheduling, FCFS, SSTF, SCAN, C-SCAN

---

## 1. Konsep File

```
FILE CONCEPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE adalah kumpulan informasi terkait dengan nama.                   │
│  Abstraksi logical storage unit oleh OS.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FILE ATTRIBUTES:                                                      │
│                                                                         │
│  ┌────────────────┬────────────────────────────────────────────────┐   │
│  │ Attribute      │ Description                                    │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ Name           │ Human-readable name (e.g., "document.txt")    │   │
│  │ Identifier     │ Unique tag (inode number)                     │   │
│  │ Type           │ File type (text, binary, executable)          │   │
│  │ Location       │ Pointer to file location on disk              │   │
│  │ Size           │ Current file size (bytes)                     │   │
│  │ Protection     │ Access control (read, write, execute)         │   │
│  │ Time & Date    │ Created, modified, accessed timestamps        │   │
│  │ User ID        │ Owner of the file                             │   │
│  └────────────────┴────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FILE TYPES:                                                           │
│                                                                         │
│  By Extension:                                                         │
│  .txt → text file      .c → C source      .exe → executable           │
│  .jpg → image          .mp3 → audio       .pdf → document             │
│                                                                         │
│  By Content:                                                           │
│  • Regular files (data, programs)                                     │
│  • Directories (folder)                                               │
│  • Special files (devices: /dev/sda, /dev/null)                       │
│  • Links (symbolic/hard links)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. File Operations

```
FILE OPERATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BASIC FILE OPERATIONS:                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  1. CREATE            2. WRITE             3. READ              │   │
│  │  ┌──────────┐        ┌──────────┐        ┌──────────┐          │   │
│  │  │ Allocate │        │ Position │        │ Position │          │   │
│  │  │  space   │        │ + Write  │        │ + Read   │          │   │
│  │  │ + entry  │        │   data   │        │   data   │          │   │
│  │  └──────────┘        └──────────┘        └──────────┘          │   │
│  │                                                                 │   │
│  │  4. REPOSITION        5. DELETE            6. TRUNCATE         │   │
│  │  ┌──────────┐        ┌──────────┐        ┌──────────┐          │   │
│  │  │  Seek    │        │ Release  │        │ Keep attr│          │   │
│  │  │ (lseek)  │        │  space   │        │ Clear    │          │   │
│  │  │          │        │ + entry  │        │  content │          │   │
│  │  └──────────┘        └──────────┘        └──────────┘          │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPEN FILE TABLE:                                                      │
│                                                                         │
│  OS menyimpan info tentang OPEN FILES:                                 │
│                                                                         │
│  Per-Process Open File Table:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ FD │ Pointer to System-Wide Table │ Access Mode │ Position     │   │
│  ├────┼──────────────────────────────┼─────────────┼──────────────┤   │
│  │ 0  │ stdin                         │ read        │ N/A          │   │
│  │ 1  │ stdout                        │ write       │ N/A          │   │
│  │ 2  │ stderr                        │ write       │ N/A          │   │
│  │ 3  │ → Entry in system table       │ read/write  │ 1024         │   │
│  └────┴──────────────────────────────┴─────────────┴──────────────┘   │
│                                                                         │
│  System-Wide Open File Table:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Entry │ File Location │ Open Count │ Access Mode │ Lock        │   │
│  ├───────┼───────────────┼────────────┼─────────────┼─────────────┤   │
│  │   0   │ inode 1234    │     3      │ read        │ shared      │   │
│  │   1   │ inode 5678    │     1      │ write       │ exclusive   │   │
│  └───────┴───────────────┴────────────┴─────────────┴─────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  C CODE EXAMPLE:                                                       │
│                                                                         │
│  int fd = open("file.txt", O_RDWR | O_CREAT, 0644);  // Create/Open   │
│  write(fd, "Hello", 5);                               // Write         │
│  lseek(fd, 0, SEEK_SET);                              // Seek to start │
│  char buf[100];                                                        │
│  read(fd, buf, 100);                                  // Read          │
│  close(fd);                                           // Close         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Directory Structure

```
DIRECTORY STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Directory = collection of nodes containing info about files.          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. SINGLE-LEVEL DIRECTORY:                                            │
│                                                                         │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │                      DIRECTORY                              │    │
│     │  ────────────────────────────────────────────────────────   │    │
│     │  │ cat │ bo │ a │ test │ data │ mail │ cont │ hex │ ...  │   │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     (+) Simple                                                         │
│     (-) Naming problem (unique names required)                        │
│     (-) No grouping                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. TWO-LEVEL DIRECTORY:                                               │
│                                                                         │
│     ┌─── Master File Directory (MFD) ────────────────────────────┐     │
│     │    User 1        User 2        User 3        User 4       │     │
│     └───────┬────────────┬────────────┬────────────┬────────────┘     │
│             │            │            │            │                   │
│             ▼            ▼            ▼            ▼                   │
│        ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐              │
│        │cat test│   │a data  │   │mail hex│   │count bo│              │
│        └────────┘   └────────┘   └────────┘   └────────┘              │
│         User File Directories (UFD)                                    │
│                                                                         │
│     (+) Each user has own namespace                                   │
│     (-) No subgrouping within user                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TREE-STRUCTURED (Hierarchical) DIRECTORY:                         │
│                                                                         │
│                            / (root)                                    │
│                              │                                         │
│            ┌─────────────────┼─────────────────┐                      │
│            │                 │                 │                      │
│           bin              home              etc                      │
│            │                 │                 │                      │
│      ┌─────┴─────┐     ┌─────┴─────┐     ┌────┴────┐                 │
│      │           │     │           │     │         │                 │
│     ls          cat  user1       user2  passwd  hosts                │
│                        │           │                                  │
│                  ┌─────┴─────┐     │                                  │
│                  │           │     │                                  │
│               docs       code    file.txt                            │
│                  │           │                                        │
│              report.pdf  main.c                                       │
│                                                                         │
│     (+) Efficient searching                                           │
│     (+) Grouping capability                                           │
│     (+) Current directory concept                                     │
│                                                                         │
│     PATH NAMES:                                                        │
│     Absolute: /home/user1/docs/report.pdf                             │
│     Relative: ./docs/report.pdf (from /home/user1)                    │
│               ../user2/file.txt (from /home/user1)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. File System Implementation

```
FILE SYSTEM IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DISK STRUCTURE:                                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Boot   │  Super  │  Free Space  │  Inode   │   Data           │   │
│  │  Block  │  Block  │  Management  │  Table   │   Blocks         │   │
│  ├─────────┼─────────┼──────────────┼──────────┼──────────────────┤   │
│  │ Boot    │ FS info │ Bitmap or    │ File     │ Actual file      │   │
│  │ loader  │ (size,  │ free list    │ metadata │ contents         │   │
│  │         │ blocks) │              │          │                  │   │
│  └─────────┴─────────┴──────────────┴──────────┴──────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INODE (Index Node) - Unix/Linux:                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         INODE                                   │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ Mode (permissions)    │ Link count    │ UID/GID           ││   │
│  │  │ File size             │ Timestamps (atime, mtime, ctime)  ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ Direct block pointers (12)                                 ││   │
│  │  │ ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐                     ││   │
│  │  │ │0 │1 │2 │3 │4 │5 │6 │7 │8 │9 │10│11│ → Data blocks       ││   │
│  │  │ └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘                     ││   │
│  │  │ Single indirect pointer → Block of pointers               ││   │
│  │  │ Double indirect pointer → Block of indirect pointers      ││   │
│  │  │ Triple indirect pointer → Block of double indirect ptrs   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INODE ADDRESSING (4KB blocks, 4-byte pointers):                       │
│                                                                         │
│  Direct:        12 × 4KB = 48 KB                                       │
│  Single ind:    1024 × 4KB = 4 MB                                      │
│  Double ind:    1024 × 1024 × 4KB = 4 GB                              │
│  Triple ind:    1024 × 1024 × 1024 × 4KB = 4 TB                       │
│                                                                         │
│  Maximum file size ≈ 4 TB (theoretical)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. File Allocation Methods

```
FILE ALLOCATION METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bagaimana disk blocks dialokasikan ke files?                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. CONTIGUOUS ALLOCATION:                                             │
│                                                                         │
│     Setiap file menempati blok-blok CONTIGUOUS.                        │
│                                                                         │
│     Directory:                                        Disk:            │
│     ┌──────┬───────┬────────┐         ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐      │
│     │ File │ Start │ Length │         │0│1│2│3│4│5│6│7│8│9│...│      │
│     ├──────┼───────┼────────┤         └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘      │
│     │ A    │   0   │   3    │          ├─A─┤ ├─B─┤ ├──C──┤            │
│     │ B    │   4   │   2    │                                          │
│     │ C    │   6   │   4    │                                          │
│     └──────┴───────┴────────┘                                          │
│                                                                         │
│     (+) Simple, fast sequential access                                │
│     (+) Efficient for reading (no seeking)                            │
│     (-) External fragmentation                                        │
│     (-) Difficult to grow file                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. LINKED ALLOCATION:                                                 │
│                                                                         │
│     Setiap block berisi pointer ke next block.                        │
│                                                                         │
│     Directory:                   Disk:                                 │
│     ┌──────┬───────┬─────┐      ┌───┐   ┌───┐   ┌───┐   ┌───┐        │
│     │ File │ Start │ End │      │ 9 │──►│16 │──►│ 1 │──►│25 │──►nil  │
│     ├──────┼───────┼─────┤      └───┘   └───┘   └───┘   └───┘        │
│     │ A    │   9   │ 25  │       B[0]    B[1]    B[2]    B[3]         │
│     └──────┴───────┴─────┘                                             │
│                                                                         │
│     (+) No external fragmentation                                     │
│     (+) Easy to grow file                                             │
│     (-) Slow random access (must traverse list)                       │
│     (-) Space overhead for pointers                                   │
│     (-) Reliability issues (broken pointer = lost data)              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. FAT (File Allocation Table):                                       │
│                                                                         │
│     Linked allocation dengan FAT table di awal disk.                  │
│                                                                         │
│     Directory:         FAT Table:              Disk:                   │
│     ┌──────┬───────┐   ┌────┬────────┐        ┌─┬─┬─┬─┬─┬─┬─┐        │
│     │ File │ Start │   │Blk │  Next  │        │0│1│2│3│4│5│6│...     │
│     ├──────┼───────┤   ├────┼────────┤        └─┴─┴─┴─┴─┴─┴─┘        │
│     │ A    │   2   │   │ 2  │   3    │                                │
│     └──────┴───────┘   │ 3  │   5    │         B[2]→B[3]→B[5]→EOF   │
│                        │ 5  │  EOF   │                                │
│                        └────┴────────┘                                │
│                                                                         │
│     (+) Random access faster (FAT in memory)                          │
│     (+) No pointers in data blocks                                    │
│     (-) FAT table can be large                                        │
│     Used in: FAT12, FAT16, FAT32, exFAT                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. INDEXED ALLOCATION:                                                │
│                                                                         │
│     Setiap file punya INDEX BLOCK berisi semua pointers.              │
│                                                                         │
│     Directory:            Index Block:        Data Blocks:             │
│     ┌──────┬─────────┐   ┌─────────────┐     ┌────┐                   │
│     │ File │ Index   │   │  Block 9    │────►│ 9  │                   │
│     ├──────┼─────────┤   │  Block 16   │────►│ 16 │                   │
│     │ A    │  Block  │──►│  Block 1    │────►│ 1  │                   │
│     │      │   19    │   │  Block 10   │────►│ 10 │                   │
│     └──────┴─────────┘   │  Block 25   │────►│ 25 │                   │
│                          │    -1       │                               │
│                          └─────────────┘                               │
│                                                                         │
│     (+) Random access efficient                                       │
│     (+) No external fragmentation                                     │
│     (-) Overhead for index block                                      │
│     (-) Max file size limited by index block size                     │
│     Used in: Unix (inode), NTFS (with variations)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Free Space Management

```
FREE SPACE MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bagaimana melacak disk blocks yang FREE?                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. BIT VECTOR (Bitmap):                                               │
│                                                                         │
│     1 bit per block: 0 = free, 1 = allocated                          │
│                                                                         │
│     Block:  0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15                     │
│     Bitmap: 0 0 1 1 1 1 1 0 0 0  1  1  0  0  1  1                     │
│                 ↑         ↑       ↑      ↑                             │
│                used     free    used   free                            │
│                                                                         │
│     (+) Simple, efficient for finding free blocks                     │
│     (+) Easy to find contiguous blocks                                │
│     (-) Large bitmap for large disks                                  │
│         1TB disk, 4KB block → 32MB bitmap                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. LINKED LIST:                                                       │
│                                                                         │
│     Free blocks linked together                                       │
│                                                                         │
│     Free list head ──► [Block 2] ──► [Block 7] ──► [Block 12] ──► nil │
│                                                                         │
│     (+) No space wasted when disk nearly full                         │
│     (-) Expensive to find n contiguous blocks                         │
│     (-) Traverse list to find free block                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. GROUPING:                                                          │
│                                                                         │
│     First free block contains addresses of n free blocks              │
│     Last of those n points to another block with n pointers...        │
│                                                                         │
│     ┌─────────────────────────────────────────────────────┐           │
│     │ Block 2:                                            │           │
│     │ [3] [4] [7] [8] [9] [12] → Block 20:              │           │
│     │                            [21] [22] [25] → ...   │           │
│     └─────────────────────────────────────────────────────┘           │
│                                                                         │
│  4. COUNTING:                                                          │
│                                                                         │
│     Keep (address, count) for contiguous free blocks                  │
│                                                                         │
│     (2, 3) → blocks 2, 3, 4 free                                      │
│     (7, 5) → blocks 7, 8, 9, 10, 11 free                              │
│                                                                         │
│     (+) Good for contiguous allocation                                │
│     (+) Compact representation                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Common File Systems

```
POPULAR FILE SYSTEMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬───────────────┬───────────────────────────────────┐    │
│  │ File System│ OS            │ Characteristics                   │    │
│  ├────────────┼───────────────┼───────────────────────────────────┤    │
│  │ FAT32      │ Win/Mac/Linux │ Simple, compatible, 4GB file max  │    │
│  │ exFAT      │ Win/Mac/Linux │ Large files, flash drives         │    │
│  │ NTFS       │ Windows       │ Journaling, ACLs, encryption      │    │
│  │ ext4       │ Linux         │ Journaling, large files, default  │    │
│  │ XFS        │ Linux         │ High performance, large files     │    │
│  │ Btrfs      │ Linux         │ CoW, snapshots, modern            │    │
│  │ APFS       │ macOS/iOS     │ Encryption, snapshots, SSD opt    │    │
│  │ HFS+       │ macOS (old)   │ Journaling, legacy Mac            │    │
│  │ ZFS        │ Solaris/BSD   │ Enterprise, data integrity        │    │
│  └────────────┴───────────────┴───────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JOURNALING:                                                           │
│                                                                         │
│  Write changes to JOURNAL first, then apply to file system.           │
│  If crash, replay journal → consistent state.                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  1. Write to Journal ──► 2. Complete  ──► 3. Write to FS       │   │
│  │     (log changes)           Journal       (apply changes)      │   │
│  │                                │                                │   │
│  │                          ┌─────┴─────┐                          │   │
│  │                          │  CRASH?   │                          │   │
│  │                          └─────┬─────┘                          │   │
│  │                                │                                │   │
│  │                          Replay journal                         │   │
│  │                          (recover)                              │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Types:                                                                │
│  • Metadata journaling (faster, data may be lost)                     │
│  • Full journaling (slower, complete protection)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Disk Scheduling

```
DISK SCHEDULING ALGORITHMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Disk access time = Seek time + Rotational latency + Transfer time    │
│                                                                         │
│  SEEK TIME dominates! Optimize dengan disk scheduling.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DISK STRUCTURE:                                                       │
│                                                                         │
│            ┌─────────────────────────────────────────────┐             │
│            │                                             │             │
│            │        Track 0   Track 50   Track 199      │             │
│            │           │         │           │          │             │
│            │  ────────▼─────────▼───────────▼───────── │             │
│            │  │░░░░░░░│█████████│░░░░░░░░░░░│█████░░░│ │             │
│            │  ─────────────────────────────────────────│             │
│            │                     ▲                      │             │
│            │                 Read/Write Head           │             │
│            │                                             │             │
│            └─────────────────────────────────────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE REQUEST QUEUE:                                                │
│  Head starts at cylinder 53                                            │
│  Queue: 98, 183, 37, 122, 14, 124, 65, 67                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.1 FCFS (First-Come-First-Served)

```
FCFS DISK SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses requests dalam urutan kedatangan.                              │
│                                                                         │
│  Queue: 98, 183, 37, 122, 14, 124, 65, 67                             │
│  Head: 53                                                              │
│                                                                         │
│  Movement:                                                             │
│  53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67                       │
│                                                                         │
│  Cylinder                                                              │
│     0    14   37   53  65 67   98   122 124       183   199           │
│     │─────┼────┼────┼───┼──┼────┼─────┼───┼─────────┼─────│           │
│           │    │    │   │  │    │     │   │         │                 │
│           │    │    └───┼──┼────┘     │   │         │                 │
│           │    │        │  └──────────┼───┘         │                 │
│           │    └────────┴────────────►│             │                 │
│           └───────────────────────────┴─────────────┘                 │
│                                                                         │
│  Total head movement:                                                  │
│  |53-98| + |98-183| + |183-37| + |37-122| + |122-14| +                │
│  |14-124| + |124-65| + |65-67|                                        │
│  = 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = 640 cylinders           │
│                                                                         │
│  (+) Fair, simple                                                      │
│  (-) Wild swing, high seek time                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 SSTF (Shortest-Seek-Time-First)

```
SSTF DISK SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Select request CLOSEST to current head position.                      │
│                                                                         │
│  Queue: 98, 183, 37, 122, 14, 124, 65, 67                             │
│  Head: 53                                                              │
│                                                                         │
│  Order:                                                                │
│  53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183                       │
│                                                                         │
│  Cylinder                                                              │
│     0    14   37   53  65 67   98   122 124       183   199           │
│     │─────┼────┼────┼───┼──┼────┼─────┼───┼─────────┼─────│           │
│           │    │    └──►├──┤    │     │   │         │                 │
│           │    ◄────────┘  │    │     │   │         │                 │
│           ◄────┘           │    │     │   │         │                 │
│                            └────┼─────┴───┴─────────►                 │
│                                                                         │
│  Total head movement:                                                  │
│  |53-65| + |65-67| + |67-37| + |37-14| + |14-98| +                    │
│  |98-122| + |122-124| + |124-183|                                     │
│  = 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59 = 236 cylinders               │
│                                                                         │
│  (+) Much better than FCFS                                            │
│  (-) Starvation possible (far requests never served)                  │
│  (-) Not optimal                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.3 SCAN (Elevator Algorithm)

```
SCAN DISK SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Head moves in ONE direction, serving all requests, then reverses.     │
│  Like an elevator.                                                     │
│                                                                         │
│  Queue: 98, 183, 37, 122, 14, 124, 65, 67                             │
│  Head: 53, moving toward 0                                             │
│                                                                         │
│  Order:                                                                │
│  53 → 37 → 14 → 0 → 65 → 67 → 98 → 122 → 124 → 183                   │
│                                                                         │
│  Cylinder                                                              │
│     0    14   37   53  65 67   98   122 124       183   199           │
│     │─────┼────┼────┼───┼──┼────┼─────┼───┼─────────┼─────│           │
│     ◄─────┼────┼────┘   │  │    │     │   │         │                 │
│     │     │    │        │  │    │     │   │         │                 │
│     └─────┴────┴────────┴──┴────┴─────┴───┴─────────►                 │
│                                                                         │
│  Total head movement:                                                  │
│  (53 → 0) + (0 → 183) = 53 + 183 = 236 cylinders                      │
│                                                                         │
│  (+) No starvation                                                     │
│  (+) Uniform wait time                                                 │
│  (-) Goes all the way to 0 (unnecessary if no request there)          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.4 C-SCAN (Circular SCAN)

```
C-SCAN DISK SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Head moves in ONE direction only. When reaches end, returns to        │
│  beginning WITHOUT serving.                                            │
│                                                                         │
│  Queue: 98, 183, 37, 122, 14, 124, 65, 67                             │
│  Head: 53, moving toward 199                                           │
│                                                                         │
│  Order:                                                                │
│  53 → 65 → 67 → 98 → 122 → 124 → 183 → 199 → 0 → 14 → 37             │
│                                                                         │
│  Cylinder                                                              │
│     0    14   37   53  65 67   98   122 124       183   199           │
│     │─────┼────┼────┼───┼──┼────┼─────┼───┼─────────┼─────│           │
│                     └───┴──┴────┴─────┴───┴─────────┴─────►           │
│     ◄─────┼────┼──────────────────────────────────────────|           │
│     │     │    │                                           (jump back)│
│     └─────┴────┘                                                       │
│                                                                         │
│  (+) More uniform wait time than SCAN                                 │
│  (+) Provides more predictable service                                │
│  (-) Always goes to end of disk                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VARIANTS:                                                             │
│  • LOOK: Like SCAN but only goes to last request                      │
│  • C-LOOK: Like C-SCAN but only goes to last request                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.5 Algorithm Comparison

```
DISK SCHEDULING COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬───────────────────────────────────────────────────┐    │
│  │ Algorithm  │ Characteristics                                   │    │
│  ├────────────┼───────────────────────────────────────────────────┤    │
│  │ FCFS       │ Simple, fair, but high seek time                 │    │
│  │ SSTF       │ Better throughput, but starvation possible       │    │
│  │ SCAN       │ No starvation, elevator-like                     │    │
│  │ C-SCAN     │ Uniform wait time, circular                      │    │
│  │ LOOK       │ Practical SCAN (stops at last request)           │    │
│  │ C-LOOK     │ Practical C-SCAN (stops at ends of queue)        │    │
│  └────────────┴───────────────────────────────────────────────────┘    │
│                                                                         │
│  Head Movement (from example):                                         │
│  FCFS: 640 cylinders                                                   │
│  SSTF: 236 cylinders                                                   │
│  SCAN: 236 cylinders                                                   │
│                                                                         │
│  Modern SSDs: No seek time! Disk scheduling less important.           │
│  But still relevant for HDDs.                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Konsep

```
SOAL:

1. Jelaskan perbedaan antara:
   a) Contiguous vs Linked allocation
   b) FAT vs Indexed allocation

2. Apa keuntungan journaling file system?

3. Sebutkan atribut-atribut file!

4. Jelaskan struktur inode di Unix!
```

### Latihan 2: Disk Scheduling

```
SOAL:

Disk queue: 45, 130, 10, 180, 75, 40, 110, 25
Head position: 60
Disk range: 0-199

Calculate total head movement for:
a) FCFS
b) SSTF
c) SCAN (moving toward 0)
d) C-SCAN (moving toward 199)
e) LOOK (moving toward 0)
```

---

## 10. Rangkuman

```
RINGKASAN FILE SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FILE CONCEPT                                                       │
│     • Named collection of related information                         │
│     • Attributes: name, type, size, location, permissions            │
│                                                                         │
│  2. FILE OPERATIONS                                                    │
│     • Create, open, read, write, seek, close, delete                  │
│     • Open file table per-process and system-wide                     │
│                                                                         │
│  3. DIRECTORY STRUCTURE                                                │
│     • Single-level, two-level, tree (hierarchical)                   │
│     • Path: absolute and relative                                      │
│                                                                         │
│  4. FILE ALLOCATION                                                    │
│     • Contiguous: Fast but fragmentation                               │
│     • Linked: No fragmentation but slow random access                │
│     • FAT: Linked with table in memory                                │
│     • Indexed: Fast random access (inode)                             │
│                                                                         │
│  5. FREE SPACE MANAGEMENT                                              │
│     • Bitmap, linked list, grouping, counting                         │
│                                                                         │
│  6. DISK SCHEDULING                                                    │
│     • FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK                         │
│     • Minimize seek time for HDDs                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 13-14.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Linux Kernel Documentation: File Systems.

---

## 12. Penutup Mata Kuliah

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    SISTEM OPERASI - SELESAI                            │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  TOPIK YANG TELAH DIPELAJARI:                                          │
│                                                                         │
│  1. Pengantar Sistem Operasi                                           │
│  2. Struktur Sistem Operasi                                            │
│  3. Manajemen Proses                                                   │
│  4. Thread dan Multithreading                                          │
│  5. Penjadwalan CPU                                                    │
│  6. Sinkronisasi Proses                                                │
│  7. Deadlock                                                           │
│  8. Manajemen Memori                                                   │
│  9. Virtual Memory                                                     │
│  10. File System                                                       │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  Selamat! Anda telah menyelesaikan mata kuliah Sistem Operasi.        │
│                                                                         │
│  "Understanding the OS is understanding the soul of the computer."    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
