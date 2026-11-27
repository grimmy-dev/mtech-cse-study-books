# Advanced Operating Systems - CIE 1 Study Book

**Scope:** Unit I (complete) and Unit II up to Two-Phase Locks.
**Sources:** [OSTEP Sec. x.y] = Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, v1.10 (2023), in `resources/advanced_operating_systems/`. [Slides U1/U2] = facilitator slides. All figures are from OSTEP.
**Not in CIE 1:** concurrent data structures, condition variables, semaphores, concurrency bugs.

| Syllabus topic | Chapter | OSTEP |
|---|---|---|
| Virtualizing CPU and memory, concurrency, persistence, design goals | 1 | Ch 2 |
| Process: abstraction, API, creation, states, data structures | 2 | Ch 4, 6 |
| fork(), wait(), exec(), other parts of the API | 3 | Ch 5 |
| File system abstractions, journaling, LFS | 4 | Ch 39, 40, 42, 43 |
| Concurrency foundations | 5 | Ch 26, 27 |
| Locks up to two-phase locks | 6 | Ch 28 |

---

# Part I - Unit I

## 1. What an Operating System Does

### 1.1 The OS and its three roles

A running program does one thing: it **executes instructions**. The processor **fetches** an instruction from memory, **decodes** it and **executes** it, billions of times per second, until the program ends. This is the **Von Neumann model**. Real CPUs run instructions out of order and in parallel, but programs assume one-at-a-time, in-order execution. [OSTEP Ch 2]

The **operating system (OS)** is the software that makes it easy to run programs (many at once), lets programs share memory and lets them use devices. It has three roles. As a **virtual machine**, it turns a physical resource (CPU, memory, disk) into a more general, easier **virtual** form of itself. As a **standard library**, it exports a few hundred **system calls** to run programs and use memory and devices. As a **resource manager**, it shares CPU, memory and disk among programs, efficiently or fairly. The central question of the course is **how** the OS virtualizes resources (mechanisms, policies, hardware support); **why** is simple: it makes the system easier to use. [OSTEP Ch 2]

### 1.2 System calls, user mode and kernel mode

Early OSes were only **libraries**, and one program ran at a time under a human operator (**batch processing**). OS code is special because it controls devices: if any program could read any disk block, any program could read any file. The **system call** (first in the Atlas computer) solves this. It differs from a procedure call because it **jumps into the OS and raises the privilege level in one step**. [OSTEP Sec. 2.6]

In **user mode** the hardware restricts the program: no direct disk I/O, no arbitrary physical memory access, no network packets. In **kernel mode** the OS has full hardware access. A **trap** instruction saves the PC, flags and registers on the **per-process kernel stack**, switches to kernel mode and jumps to a **trap handler**. **Return-from-trap** restores the registers and goes back to user mode. Three rules make this safe: the OS installs the **trap table** at boot (a privileged instruction); user code passes only a **system-call number**, which the handler validates, never a kernel address; and `open()` looks like a C call because it *is* a call into libc, but the **trap inside libc** changes privilege. [OSTEP Sec. 6.2]

![OSTEP Figure 6.2](img/aos_fig6_2.png)

### 1.3 The four themes: CPU, memory, concurrency, persistence

**Virtualizing the CPU.** `cpu.c` spins for one second, prints its argument and repeats. Four copies on **one** CPU (`./cpu A & ./cpu B & ./cpu C & ./cpu D &`) print A B D C A B D C... and all seem to run at once. The OS, with hardware help, gives the **illusion of many virtual CPUs**. Which program runs next is a **policy**; the ability to switch is a **mechanism**. [OSTEP Sec. 2.1]

**Virtualizing memory.** Memory is an array of bytes, accessed on every load, store and instruction fetch. Two copies of `mem.c` each `malloc()` an integer, print its address and increment it every second. Both print the **same address** 0x200000, yet each updates its own value. Each process has a **private virtual address space** that the OS and the **MMU** map to different physical memory, so one process cannot affect another or the OS. (The addresses match only because **address-space randomization**, a defence against stack smashing, was off.) [OSTEP Sec. 2.2; Slides U1]

**Concurrency.** Two threads each run `counter++` N times on a shared counter. With N = 1000 the result is 2000; with N = 100,000 it is 143,012, then 137,298. `counter++` is **three instructions** (load, add, store) that do **not execute atomically**, so threads interleave and lose updates. The problem first arose inside the OS; now every multi-threaded program has it. Chapters 5 and 6 solve it. [OSTEP Sec. 2.3]

**Persistence.** DRAM is **volatile**, so data must go to a hard disk or SSD. The **file system** manages it. Unlike CPU and memory, the OS does **not** give each program a private virtual disk, because users want to **share** files (editor writes `main.c`, compiler reads it, shell runs the result). `io.c` calls `open()`, `write()`, `close()`. The file system decides where the data goes, tracks it in its structures, **delays writes** to batch them, and uses **journaling or copy-on-write** to survive crashes (Chapter 4). [OSTEP Sec. 2.4]

### 1.4 Virtualizing the whole machine: the hypervisor

A **virtual machine monitor (VMM)**, or **hypervisor**, sits between one or more OSes and the hardware. Each OS thinks it controls the machine; the VMM really does, and multiplexes the OSes. It is "an OS for OSes", and its main goal is **transparency**. It uses **limited direct execution** like an OS; instead of a context switch it performs a **machine switch** (saving the full machine state, including privileged state) and it intercepts privileged operations of the guest OS. Reasons to use it: **server consolidation** (fewer machines, lower cost), running another OS's applications on a desktop, **testing and debugging** on many OS versions, **isolation** between VMs, and easy backup and cloning. [OSTEP App. B.1-B.3; Slides U1]

### 1.5 Design goals and how they arose

| Goal | Meaning |
|---|---|
| **Abstraction** | Convenient, easy-to-use system; write programs without knowing the hardware. |
| **Performance** | Minimize OS overhead in time (instructions) and space (memory, disk). |
| **Protection / isolation** | One process must not harm another or the OS; **isolation** is the key to protection. |
| **Reliability** | The OS must run non-stop; if it fails, every application fails. |
| **Energy efficiency, security, mobility** | Save power; defend against malicious code; run on small devices. |

[OSTEP Sec. 2.5]

The history explains the goals. **Libraries** came first (batch processing). Then **protection**: system calls with privilege levels. Then **multiprogramming** on minicomputers: the OS switched between jobs while one waited for slow I/O, which forced **memory protection** and created **concurrency** problems from interrupts; UNIX (Thompson, Ritchie) simplified ideas from Multics. Early PCs (DOS, early Mac OS) forgot protection and used **cooperative scheduling**, where one stuck program hung the system; Mac OS X, Windows NT and Linux brought the ideas back. [OSTEP Sec. 2.6]

### Exam practice - Chapter 1

**Q1. Explain the three roles of an OS and show how it virtualizes the CPU. [5+5]** Three roles with reasons; cpu.c, four copies on one CPU, time sharing, mechanism and policy.

**Q2. Two programs print the same address but update separate values. Why? Why no private disk? [6+4]** Private virtual address spaces mapped by OS + MMU; ASLR off. Files are shared across processes.

**Q3. Differentiate a system call from a procedure call. How is a jump to any kernel address prevented? [5+5]** Trap raises privilege; trap table at boot; validated system-call number; OSTEP Fig 6.2.

---

## 2. The Process Abstraction

### 2.1 Process, time sharing, mechanism and policy

A **process is a running program**. The program is lifeless bytes on disk; the OS gets them running. A system seems to run hundreds of processes on a few CPUs through **time sharing**: run one process, stop it, run another. The cost is that each runs more slowly. (Contrast **space sharing**, where a resource is divided, as disk blocks are among files.) [OSTEP Ch 4]

A **mechanism** answers a **how** question, for example the **context switch**. A **policy** answers a **which** question, for example the **scheduling policy**, which uses history, workload knowledge and performance metrics. Designers **separate policy from mechanism** so a policy can change without redesigning the mechanism: a form of **modularity**. [OSTEP Ch 4]

### 2.2 Machine state and the process API

A process is described by its **machine state**: its **address space** (code, static data, heap, stack), its **registers**, the **program counter (PC)**, the **stack pointer and frame pointer**, and **I/O information** such as open files. [OSTEP Sec. 4.1]

Every OS offers a process API with five parts: **create** (shell command, icon click), **destroy** (kill a runaway process), **wait** (for a process to stop), **miscellaneous control** (suspend and resume), and **status** (run time, state). [OSTEP Sec. 4.2]

### 2.3 Process creation

![OSTEP Figure 4.1](img/aos_fig4_1.png)

To create a process the OS: (1) **loads the code and static data** from the executable on disk into the address space; (2) allocates the **stack** and fills in `argc` and `argv`; (3) may allocate a small **heap** for `malloc()`, growing it later; (4) sets up **I/O**: in UNIX every process starts with file descriptors **0 (stdin), 1 (stdout), 2 (stderr)**; (5) jumps to `main()`. Early OSes loaded **eagerly** (all at once, slower start, may load unused parts); modern OSes load **lazily** (pieces on demand, faster start), which needs paging and swapping. [OSTEP Sec. 4.3; Slides U1]

### 2.4 Process states

![OSTEP Figure 4.2](img/aos_fig4_2.png)

A process is **Running** (executing), **Ready** (could run, but the OS chose another), or **Blocked** (waiting for an event, such as I/O, before it can run). Ready → Running is **scheduled**; Running → Ready is **descheduled**; Running → Blocked happens when it **starts I/O**; Blocked → Ready when the **I/O completes**. There is **no Blocked → Running** and **no Ready → Blocked** transition. [OSTEP Sec. 4.4]

In OSTEP's two traces, two CPU-only processes simply run one after the other (8 ticks). In the second, P0 runs 3 ticks and starts an I/O; P1 runs while P0 is blocked; the I/O completes and P0 becomes ready; P1 finishes; P0 runs to the end (10 ticks). The OS made two decisions: run P1 during the I/O (**better utilization**), and not switch back to P0 when the I/O completed (a **scheduler policy** choice). [OSTEP Sec. 4.4, Fig 4.3-4.4]

**Worked numerical 2.1.** P0 runs 3 ticks, does a 3-tick I/O, runs 2 more ticks; P1 needs 5 ticks. (a) Switching on I/O: P0 1-3, P1 4-8 (P0 blocked 4-6, ready 7-8), P0 9-10 → **10 ticks, 100% busy**. (b) No switching: P0 1-3, idle 4-6, P0 7-8, P1 9-13 → **13 ticks, 10/13 = 76.9% busy**. The blocked state lets the OS overlap I/O with computation.

### 2.5 Process data structures

The OS keeps a **process list** (task list) of ready processes, tracks the running one, and tracks blocked processes so it can wake the right one when I/O completes. Each entry is a **Process Control Block (PCB)**, also called a process descriptor: a C structure holding the **PID**, **state**, **saved register context** (PC, SP), **memory** information, **kernel stack**, **parent**, **open files** and **current directory**. The xv6 `struct proc` has exactly these fields, and its states are `UNUSED, EMBRYO, SLEEPING, RUNNABLE, RUNNING, ZOMBIE`. **EMBRYO** is the initial state during creation. **ZOMBIE** is the final state: the process has exited but is not cleaned up, so the parent can read its **return code** (0 usually means success) with `wait()`, which also lets the OS free the PCB. [OSTEP Sec. 4.5; Slides U1]

### 2.6 How the OS switches processes: limited direct execution

The OS runs a program **directly on the CPU** for speed, but with limits: **limited direct execution (LDE)**. Two problems arise. First, **restricted operations**: solved with user/kernel mode, system calls and the trap table (Sec. 1.2). Second, **regaining control**: when a process runs, the OS does not. In the **cooperative** approach (early Mac OS, Xerox Alto) the OS waits for system calls, `yield`, or illegal operations; an infinite loop forces a reboot. The **non-cooperative** approach uses a **timer interrupt**: at boot the OS installs a timer handler and starts the timer (both privileged); every few milliseconds the hardware interrupts the process, saves its state, and runs the OS handler. [OSTEP Sec. 6.1-6.3]

![OSTEP Figure 6.3](img/aos_fig6_3.png)

Then the **scheduler** decides whether to switch. A **context switch** saves the current process's registers and restores the next one's, and switches to the next process's kernel stack, so **return-from-trap resumes a different process**. There are **two register saves**: on the timer interrupt the **hardware** saves the *user* registers on the process's kernel stack; in `switch()` the **OS** saves the *kernel* registers into the PCB (xv6 `struct context`). In 1996 a system call took about 4 µs and a context switch about 6 µs; modern systems are sub-microsecond. With 6 µs per switch, switching every 10 ms wastes **0.06%** of the CPU; every 1 ms, **0.6%**. [OSTEP Sec. 6.3, aside]

### Exam practice - Chapter 2

**Q1. Define a process. Describe its machine state and the steps to create it. [4+6]** Program vs process; address space, registers, PC, SP/FP, open files; five creation steps; eager vs lazy; OSTEP Fig 4.1.

**Q2. Draw the state diagram and trace two processes where one does I/O. [4+6]** OSTEP Fig 4.2; trace and the two OS decisions; Worked numerical 2.1.

**Q3. What is a PCB? Explain its role in a context switch. [5+5]** PCB fields; timer interrupt, two register saves, kernel-stack switch, return-from-trap; zombie and wait().

---

## 3. The Process API: fork(), wait(), exec()

### 3.1 fork()

`fork()` creates a new process that is an **almost exact copy of the caller**. Both processes then **return from fork()**. The child does **not** start at `main()`, which is why a "hello" printed before `fork()` appears once. The child has its **own copy** of the address space, registers and PC. The difference is the **return value**: the parent gets the **child's PID** (> 0), the child gets **0**, and on failure the parent gets **-1** and no child exists. Because both processes are runnable, the **scheduler** decides which runs first, so the output order is **not deterministic**. [OSTEP Sec. 5.1; Slides U1]

```c
int rc = fork();
if (rc < 0)       { fprintf(stderr, "fork failed\n"); exit(1); }
else if (rc == 0) { printf("child (pid:%d)\n", (int) getpid()); }
else              { printf("parent of %d (pid:%d)\n", rc, (int) getpid()); }
```

### 3.2 wait()

`wait()` (or `waitpid()`) makes the parent **block until a child exits**; it returns the child's PID. With `wait()` in the parent's branch, the **child always prints first** in the normal case: if the child runs first it prints first; if the parent runs first it blocks in `wait()` until the child exits. (The man page lists a few cases where `wait()` returns earlier.) [OSTEP Sec. 5.2]

### 3.3 exec()

`exec()` runs a **different program**. Given an executable and arguments, it **loads** the new code and static data, **overwrites** the current code segment and static data, **re-initializes** the heap and stack, and passes the arguments as `argv`. It does **not create a process**: the **PID stays the same**, and a **successful exec() never returns**, so code after it never runs. Linux has six variants: `execl, execlp, execle, execv, execvp, execvpe`. In OSTEP's p3.c the child calls `execvp("wc", ...)` and the output `29 107 1030 p3.c` appears between the child and parent lines. [OSTEP Sec. 5.3; Slides U1]

| fork() | exec() |
|---|---|
| Creates a new process with a new PID | Replaces the program; same PID |
| Returns twice (parent and child) | Returns only on failure |
| Both processes continue | Old program does not continue |

### 3.4 Why fork() and exec() are separate

The split lets the **shell run code after fork() but before exec()** to change the new program's environment. The shell loop is: print prompt, read command, `fork()`, child `exec()`s the command, parent `wait()`s, repeat. For **redirection** (`wc p3.c > newfile.txt`) the child calls `close(STDOUT_FILENO)` and then `open("newfile.txt", ...)`; UNIX gives the **lowest free descriptor**, which is now **1**, and **open descriptors survive exec()**, so `wc` writes to the file. **Pipes** work similarly with `pipe()`: one process's output and another's input connect to an in-kernel queue (`grep -o foo file | wc -l`). All this works **without changing the programs being run**. (A 2019 paper argues for simpler APIs such as `spawn()`.) [OSTEP Sec. 5.4, 5.7]

### 3.5 fork() and open files; other API calls

Each process has a private **descriptor array**; each descriptor points to an entry in the system-wide **open file table**, which holds the **offset**, a **reference count** and a pointer to the inode. After `fork()`, parent and child **share** the entry, so if the child calls `lseek(fd, 10, SEEK_SET)`, the parent also sees **offset 10**. The entry is freed when both close the file. `dup()` / `dup2()` also make a second descriptor for the same entry. [OSTEP Sec. 39.6]

![OSTEP Figure 39.3](img/aos_fig39_3.png)

Other calls: `getpid()` returns the PID; `exit()` ends the process with a status; `waitpid()` waits for a specific child; `kill()` sends a **signal**; `signal()` installs a handler. Control-C sends **SIGINT** (terminate), Control-Z sends **SIGTSTP** (pause; resume with `fg`). Signals can go to **process groups**. A **user** can control only their own processes; the **superuser (root)** can control all and should be used rarely. Tools: `ps`, `top`, `kill`, `killall`. [OSTEP Sec. 5.5-5.6; Slides U1]

### 3.6 Numericals on fork() (outputs verified by running)

**Fork in a loop:** `for (i = 0; i < 3; i++) fork(); printf("hi\n");` Each fork doubles the processes: **2³ = 8 lines**, **7 children**. Rule: n sequential forks give **2ⁿ processes, 2ⁿ - 1 children**.

```
start          P
after fork 1   P                C1
after fork 2   P       C2       C1       C3
after fork 3   P  C4   C2  C6   C1  C5   C3  C7    = 8 processes
```

**Fork in a branch:** `if (fork() == 0) fork(); printf("X\n");` Parent P, child C; only C forks again → P, C, D = **3 lines**.

**Short-circuit:** `fork(); fork() && fork(); printf("Z\n");` Line 1 gives 2 processes. In each, the first fork's parent (non-zero) runs the second fork, the child (0) short-circuits; each becomes 3. Total **2 × 3 = 6 lines**.

**Private copy:** `x = 10; fork();` child does `x += 5` → child prints **15**, parent prints **10**.

**Buffered output:** `printf("A"); fork(); printf("B\n");` (output to a pipe) prints **"AB" twice**: the unflushed "A" sits in the stdio buffer in user memory, which fork() copies. `fflush(stdout)` before fork prints "A" once.

### Exam practice - Chapter 3

**Q1. Explain fork() with code and output. Why is the order not deterministic, and how does wait() fix it? [6+4]**

**Q2. What does exec() do? Why separate fork() and exec()? Show how a shell redirects output. [3+3+4]**

**Q3. How many lines and children: `for(i=0;i<4;i++) fork(); printf("hi\n");` [5+5]** 16 lines, 15 children; draw the tree.

**Q4. Parent opens a file, forks, child calls lseek(fd, 10, SEEK_SET). Parent's offset? Explain. [4+6]** 10; shared open file table entry; OSTEP Fig 39.3.

---

## 4. File Systems and Persistence

### 4.1 Files and directories

A **file** is a **linear array of bytes** with a low-level name, its **inode number (i-number)**. The OS does not interpret the contents. A **directory** also has an i-number; its contents are **(name, i-number)** pairs, which can point to files or directories, forming a **directory tree** from the **root** `/`. A file is named by its **absolute pathname** (`/foo/bar.txt`). Suffixes like `.c` are only **conventions**. UNIX names almost everything (devices, pipes, processes) through the file system. [OSTEP Sec. 39.1]

![OSTEP Figure 39.1](img/aos_fig39_1.png)

### 4.2 The file system interface

`open("foo", O_CREAT|O_WRONLY|O_TRUNC, S_IRUSR|S_IWUSR)` creates (if absent), opens for writing, and truncates the file. It returns a **file descriptor**: a small integer, **private per process**, that acts as a **capability** to read or write. The first `open()` returns **3**, because **0, 1, 2** are already open. `read(fd, buf, size)` returns the bytes read; **0 means end of file**. [OSTEP Sec. 39.3-39.4]

For each open file the OS keeps a **current offset** in `struct file` (part of the **open file table**). A read or write of N bytes adds N; `lseek(fd, offset, whence)` sets it explicitly (`SEEK_SET`, `SEEK_CUR`, `SEEK_END`). **lseek() does not move the disk head**; it only changes a variable in memory. Opening the same file twice gives **two independent entries and offsets**. [OSTEP Sec. 39.5]

**Worked numerical 4.1.** 300-byte file: `open` → 3, offset 0; three `read(fd, buf, 100)` → 100 each, offsets 100, 200, 300; fourth read → **0** (EOF), offset 300; `lseek(fd, 200, SEEK_SET)` → 200; `read(fd, buf, 50)` → 50, offset **250**.

`write()` normally only **buffers** data (5-30 s); `fsync(fd)` **forces** the file's dirty data to disk (sometimes the directory needs `fsync()` too). `rename(old, new)` is **atomic** with respect to crashes, so editors update a file safely: write `foo.txt.tmp`, `fsync()`, `close()`, `rename("foo.txt.tmp", "foo.txt")`. [OSTEP Sec. 39.7-39.8]

**Metadata** (data about a file) comes from `stat()`: inode number, mode, **link count**, owner, size, blocks, and access/modify/change times. It is stored in the **inode**. Directories: `mkdir()` creates one with **"."** and **".."**; programs **cannot write a directory directly**; `opendir/readdir/closedir` read entries; `rmdir()` works only on an **empty** directory. [OSTEP Sec. 39.9-39.13]

**Hard links and unlink().** `link(old, new)` (`ln`) adds another name for the **same inode**; nothing is copied. Creating a file = making an inode + **linking** a name to it, so removal is `unlink()`: it removes one name and **decrements the link count**; the inode and blocks are freed **only at count 0**. Trace: create file (1), `ln file file2` (2), `ln file2 file3` (3), `rm file` (2), `rm file2` (1), `rm file3` (0, freed). [OSTEP Sec. 39.14]

**Symbolic links** (`ln -s`) are a **third file type** whose **data is the target's pathname** (a link to "file" is 4 bytes). Unlike hard links, they can point to **directories** and **across file systems**, do not change the link count, and **dangle** if the target is removed. [OSTEP Sec. 39.15]

**Permissions** `-rw-r--r--`: type, then read/write/execute for **owner, group, other**; octal r = 4, w = 2, x = 1, so `chmod 600` = `rw-------`. For a directory, x allows `cd` and (with w) creating files. AFS uses **access control lists**. `mkfs` writes an empty file system to a partition; `mount` attaches it at a **mount point**, unifying many file systems in one tree. [OSTEP Sec. 39.16-39.17]

### 4.3 Inside a simple file system (vsfs)

![OSTEP Sec. 40.2 vsfs layout](img/aos_vsfs.png)

The disk is divided into **4 KB blocks**. vsfs on 64 blocks: **superblock** (block 0: number of inodes and data blocks, inode table start, magic number; read at mount), **inode bitmap** and **data bitmap** (one bit per object, 0 = free), **inode table** (5 blocks × 16 inodes of 256 B = **80 inodes = max files**), and **data region** (56 blocks). [OSTEP Sec. 40.2]

**Inode** = **index node**; the i-number indexes the inode array. **Worked numerical 4.2:** inode table at 12 KB, 256-byte inodes, 512-byte sectors. Inode 32 → offset 32 × 256 = 8 KB → address **20 KB** → sector 20 × 1024 / 512 = **40**. Inode 50 → block (50 × 256) / 4096 = 3 → sector (3 × 4096 + 12288) / 512 = **48**. [OSTEP Sec. 40.3]

The inode holds type, size, owner, permissions, times, link count and **pointers to data blocks**. The **multi-level index** uses direct pointers plus **single**, **double** and **triple indirect** pointers (blocks full of pointers). It is an imbalanced tree because **most files are small** (about 2 KB most common). Alternatives are **extents** (pointer + length; XFS, ext4) and **linked allocation** (the FAT file system). [OSTEP Sec. 40.3]

**Worked numerical 4.3 (max file size).** 4 KB blocks, 4-byte pointers → 1024 pointers per block. 12 direct = **48 KB**; + single indirect = (12 + 1024) × 4 KB = **4144 KB**; + double indirect = (12 + 1024 + 1024²) × 4 KB ≈ **4 GB**; + triple indirect ≈ **4 TB**.

**Access paths.** `open("/foo/bar")` walks the path from the root (i-number **2**): root inode, root data, foo inode, foo data, bar inode (**5 reads**). Each `read()` = read inode, read data, write inode (access time) = **3 I/Os**; **bitmaps are not read** for reads. Creating `/foo/bar` costs **10 I/Os**; each allocating `write()` costs **5** (read/write data bitmap, read/write inode, write data). **Worked numerical 4.4:** read a 3-block file = 5 + 9 = **14 I/Os**; create + write 3 blocks = 10 + 15 = **25 I/Os**. Caching hides much of this. [OSTEP Sec. 40.6-40.7]

### 4.4 The crash-consistency problem and fsck

Appending one block changes **three** blocks: the inode **I[v2]** (size 2, pointer to block 5), the data bitmap **B[v2]** and the data **Db**. The disk writes one at a time, so a crash can leave a partial update. Only Db written: no problem for consistency (data lost). Only I[v2]: **garbage** read and bitmap/inode **inconsistency**. Only B[v2]: inconsistency and a **space leak**. I[v2] + B[v2]: metadata consistent but **garbage** data. I[v2] + Db: inconsistent with the old bitmap. B[v2] + Db: inconsistent, and nobody knows which file owns block 5. The goal is to move the disk **atomically** from one consistent state to the next. [OSTEP Sec. 42.1]

**fsck** fixes inconsistencies at boot, before mount. It checks the **superblock**; rebuilds **bitmaps** from the inodes (trusting the inodes); checks **inode state**; recounts **link counts** by walking the tree (orphans go to `lost+found`); resolves **duplicate** pointers; clears **bad** pointers; and checks **directories** ("." and ".." first). It cannot detect garbage data, and it is **too slow**: it scans the whole disk to repair a few blocks. [OSTEP Sec. 42.2]

### 4.5 Journaling (write-ahead logging)

**Before overwriting structures in place, first write a note describing the update** to a **journal** (log). After a crash, read the note and redo the update. Used by ext3/ext4, JFS, XFS, NTFS. ext3 = ext2 block groups + a journal. [OSTEP Sec. 42.3]

![OSTEP ext3 layout](img/aos_ext3.png)

**Data journaling** writes a **transaction**: **TxB** (final addresses, transaction ID), the exact block contents (**physical logging**; **logical logging** would store a compact description), and **TxE**. Writing all five blocks at once is unsafe: the disk may write TxB, I, B, TxE and lose Db, leaving a valid-looking transaction with garbage. So TxE is written **only after** the rest completes, as a single **512-byte (atomic)** write. Then **checkpointing** writes the blocks to their final places. [OSTEP Sec. 42.3]

![OSTEP data journaling transaction](img/aos_txdata.png)

The protocol: (1) **journal write** of TxB and contents; (2) **journal commit** of TxE; (3) **checkpoint**; (4) **free** the transaction in the journal superblock. **Recovery:** a crash before commit → skip the update; after commit → **replay** committed transactions (**redo logging**); a crash during checkpoint is harmless (blocks rewritten). ext4 adds a **transaction checksum** so the whole transaction can be written at once. Updates are **batched** into one global transaction (for example every 5 s), and the journal is a **circular log** whose superblock marks the transactions not yet checkpointed. [OSTEP Sec. 42.3]

![OSTEP circular journal](img/aos_journal_circ.png)

**Ordered (metadata) journaling** avoids writing data twice: only TxB, I[v2], B[v2], TxE go to the journal, and **Db is written first** to its final place. Otherwise recovery could replay metadata that points to garbage. The protocol: (1) data write; (2) journal metadata write; (3) commit (TxE) only after 1 and 2 complete; (4) checkpoint metadata; (5) free. The rule: **write the pointed-to object before the object that points to it**. ext3 offers data, ordered and unordered modes; NTFS and XFS use metadata journaling. [OSTEP Sec. 42.3]

![OSTEP Figure 42.2](img/aos_fig42_2.png)

**Worked numerical 4.5 (block writes per append).** No journal: **3**. Data journaling: 5 journal + 3 checkpoint = **8**. Ordered: Db once + 4 journal + 2 checkpoint = **7**.

**Block reuse:** a deleted directory block reused for a new file's (unjournaled) data would be overwritten by replay of the old directory data; ext3 writes a **revoke record**, and recovery never replays revoked blocks. Other approaches: **soft updates** (careful write ordering), **copy-on-write** (ZFS; LFS), **backpointer-based consistency**, **optimistic crash consistency**. Journaling cuts recovery from **O(disk size)** to **O(log size)**. [OSTEP Sec. 42.3-42.5]

### 4.6 Log-structured file systems (LFS)

Rosenblum and Ousterhout's observations: **memory grows**, so disk traffic becomes mostly **writes**; **sequential I/O** is far faster than random; FFS needs many small writes to create one file; and file systems are not **RAID-aware** (small-write problem). LFS **buffers all updates, including metadata, in an in-memory segment** and writes the full segment **sequentially to free space**. It **never overwrites in place**. [OSTEP Ch 43]

**Worked numerical 4.6 (why sequential).** T(I/O) = seek + rotation + transfer. Cheetah 15K.5: seek 4 ms; 15,000 RPM → 4 ms per rotation → **2 ms** average; 125 MB/s. Random 4 KB: ≈ **6 ms → 0.66 MB/s**. Sequential 100 MB: ≈ 800 ms → **125 MB/s**, about 200 times faster. [OSTEP Sec. 37.4]

![OSTEP LFS segment](img/aos_lfs_segment.png)

Sequential order alone is not enough (the disk rotates between small writes), so LFS uses **write buffering** into large **segments**. Each write pays positioning T(pos), then transfers at R(peak). For D MB, R(eff) = D / (T(pos) + D / R(peak)). Setting R(eff) = F × R(peak) gives **D = F / (1 - F) × R(peak) × T(pos)**. **Worked numerical 4.7:** T(pos) = 10 ms, R(peak) = 100 MB/s → F = 0.9: **9 MB**; 0.95: **19 MB**; 0.99: **99 MB**. [OSTEP Sec. 43.2-43.3]

Inodes now **move** with every write, so LFS adds the **inode map (imap)**: i-number → address of the latest inode. Imap chunks are written **inside the segments**. A fixed **checkpoint region (CR)** points to the latest imap chunks and is updated about every **30 s**. To read: CR → **cache the whole imap** → inode → data, so reads cost about the same as in a normal file system. Directories store **i-numbers**, so a moved inode changes only the imap: this avoids the **recursive update problem**. [OSTEP Sec. 43.4-43.8]

![OSTEP checkpoint region and imap](img/aos_lfs_cr.png)

**Garbage collection.** Old versions of blocks are **garbage** (overwriting block 0 leaves the old data and old inode dead; appending leaves only the old inode dead). The **cleaner** works **segment by segment**: read M segments, write the live blocks into N < M new segments, free the M old ones. **Liveness**: the **segment summary block** records (inode N, offset T) for each block at address A; the block is live if `inode[T] == A` after looking up N in the imap; **version numbers** shortcut this. **Policy**: clean when idle or when the disk is full; clean **cold** segments sooner and **hot** segments later. [OSTEP Sec. 43.9-43.11]

**Crash recovery:** two CRs at the disk ends, written alternately with a timestamp in the header and last block; use the latest CR with **matching timestamps**. Then **roll forward** from the end of the log to recover recent segments. LFS is **copy-on-write** (shadow paging); its ideas live on in **WAFL** (snapshots), **ZFS**, **btrfs** and flash SSDs. [OSTEP Sec. 43.12-43.13]

| | Journaling | LFS |
|---|---|---|
| Goal | Crash consistency, fast recovery | Write performance |
| Updates | Journal, then **in place** | **Never in place**; log only |
| Find inodes | Fixed inode table | imap via checkpoint region |
| Extra cost | Journal writes (data twice in data mode) | Cleaning segments |
| Recovery | Replay committed transactions | Latest valid CR + roll forward |

### Exam practice - Chapter 4

**Q1. Explain file and directory abstractions; compare hard and symbolic links; why unlink()? [4+6]**

**Q2. Explain the crash-consistency problem with the append example. Why is fsck not enough? [6+4]**

**Q3. Explain data journaling and recovery. How does ordered journaling reduce cost, and why must data go first? [5+5]**

**Q4. With T(pos) = 10 ms and R(peak) = 100 MB/s, derive how much LFS must buffer for 90% and 95% of peak. [6+4]** 9 MB, 19 MB.

**Q5. How does LFS find inodes? Explain imap, CR and the recursive update problem. [6+4]**

**Q6. Explain LFS garbage collection (mechanism and policy) and crash recovery. [6+4]**

**Q7. 4 KB blocks, 4-byte pointers, 12 direct + single + double indirect: max file size? I/Os to create /foo/bar and write 2 blocks? [5+5]** ≈ 4 GB; 10 + 10 = 20.

---

# Part II - Unit II (up to Two-Phase Locks)

## 5. Concurrency: The Problem Locks Solve

### 5.1 Threads, concurrency and parallelism

A multi-threaded program has **more than one point of execution** (several PCs). Each **thread** is like a process, except that **threads share one address space**. Each thread has its own **PC, registers and stack** (thread-local storage); its state is saved in a **thread control block (TCB)**, as a process's is in a PCB. A thread switch is a context switch **without changing the address space** (no page-table switch). [OSTEP Ch 26]

![OSTEP Figure 26.1](img/aos_fig26_1.png)

**Concurrency** means several tasks whose progress **overlaps in time**; one core can interleave them. **Parallelism** means tasks run **at the same instant** on several cores. Concurrency can exist without parallelism. [Slides U2] Threads are used for **parallelism** (split work across CPUs) and to **avoid blocking on slow I/O** (one thread waits, another computes), as in web servers and DBMSs. Processes suit logically separate tasks; threads suit tasks that share data. [OSTEP Sec. 26.1]

`pthread_create(&t, attr, start_routine, arg)` starts a thread in a function; `pthread_join(t, &ret)` waits for it and collects its return value. The `void *` argument and return type allow any data; **never return a pointer to the thread's own stack**. The order of execution is decided by the **scheduler**: a thread created first may run last, so "B" can print before "A". [OSTEP Sec. 26.2, 27.1-27.2]

### 5.2 The race condition

Two threads each add 1 to a shared `counter` ten million times; the result should be 20,000,000 but is 19,345,221, then 19,221,041. `counter = counter + 1` compiles to three instructions: `mov 0x8049a1c, %eax` (load), `add $0x1, %eax`, `mov %eax, 0x8049a1c` (store). [OSTEP Sec. 26.3-26.4]

| Step | Thread 1 | Thread 2 | eax (running thread) | counter |
|---|---|---|---|---|
| 1 | load | | 50 | 50 |
| 2 | add | | 51 | 50 |
| 3 | *interrupt: save T1, restore T2* | | | 50 |
| 4 | | load | 50 | 50 |
| 5 | | add | 51 | 50 |
| 6 | | store | 51 | 51 |
| 7 | *interrupt: save T2, restore T1* | | 51 | 51 |
| 8 | store | | 51 | **51** |

The code ran twice but counter went from 50 to **51**, not 52: T1 stored its stale register value over T2's result. The bank example is the same: balance ₹1,000, threads A and B each withdraw ₹700; both read 1,000, both compute 300, both write 300, so ₹1,400 is paid and ₹300 remains (a **lost update**). [OSTEP Fig 26.7; Slides U2]

### 5.3 Key terms, atomicity and requirements

A **critical section** is code that accesses a shared resource and **must not run in more than one thread at once**. A **race condition** (data race) occurs when threads enter it at about the same time and the result depends on timing. A program with races is **indeterminate**: output varies between runs. **Mutual exclusion** guarantees that if one thread is in the critical section, others are kept out. (Terms from Dijkstra.) [OSTEP Sec. 26.4]

**Atomic** means "as a unit", **all or nothing**: an interrupt finds an instruction either not started or complete. One atomic instruction per operation is impossible (an "atomic B-tree update" instruction makes no sense), so the hardware provides **a few useful instructions** and, with OS help, we build general **synchronization primitives**. The same idea appears as **transactions** in databases and as journaling/copy-on-write in file systems (Chapter 4). [OSTEP Sec. 26.5, Tip]

Code around a critical section has four parts: **entry** (request access), **critical section**, **exit** (release), **remainder**. A correct solution needs **mutual exclusion** (at most one thread inside), **progress** (if the section is free, the choice of the next thread is not postponed indefinitely) and **bounded waiting** (a limit on how often others enter before a waiting thread). These map to the textbook's lock criteria: correctness and fairness. [Slides U2] The OS was the **first concurrent program**: kernel structures such as bitmaps, inodes, page tables and process lists are critical sections because an interrupt can come at any time. [OSTEP Sec. 26.7]

### Exam practice - Chapter 5

**Q1. Show with the assembly trace how an update is lost; define race condition, critical section, indeterminate, mutual exclusion. [6+4]**

**Q2. Differentiate thread and process (draw the two-thread address space) and concurrency vs parallelism. [6+4]**

**Q3. State the requirements of a critical-section solution. Why not one atomic instruction per operation? [5+5]**

---

## 6. Locks

Locks make a critical section behave **as if it were one atomic instruction**. The chapter builds locks step by step, each fixing the weakness of the last: disable interrupts (fails on multiple CPUs) → flag with load/store (incorrect) → test-and-set, CAS, LL/SC spin locks (correct, unfair) → ticket lock (fair, still spins) → yield (less spinning, starvation) → queue with park/unpark (sleeps, fair) → futex and two-phase locks (fast common case, sleep when needed). [OSTEP Ch 28]

### 6.1 Basic idea and Pthread locks

A lock is a **variable** that is **available** (free) or **acquired** (held by exactly one thread, the **owner**). `lock()` returns only when the caller holds the lock; `unlock()` frees it and lets a waiting thread acquire it. Locks give the programmer some control over scheduling: **at most one thread is active in the locked code**. [OSTEP Sec. 28.1]

POSIX calls a lock a **mutex** (mutual exclusion). Initialize it with `PTHREAD_MUTEX_INITIALIZER` or `pthread_mutex_init(&lock, NULL)`; use `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_mutex_trylock` (fails with EBUSY instead of waiting), `pthread_mutex_timedlock`, and `pthread_mutex_destroy`. Always **initialize**, **check return codes** (use wrappers), and make **every access follow the same locking protocol**. One lock for everything is **coarse-grained**; a lock per data structure is **fine-grained** and allows more concurrency. [OSTEP Sec. 27.3, 28.2; Slides U2]

### 6.2 Building and evaluating a lock

Building a lock needs **hardware** (atomic instructions) and **OS** support. The check of the lock state and its change must be **one indivisible operation**; `volatile` does not make an operation atomic. [OSTEP Sec. 28.3; Slides U2] Evaluate every lock on three criteria: **correctness** (does it provide mutual exclusion?), **fairness** (can a waiting thread **starve**?), and **performance** in three cases: no contention, contention on **one CPU**, and contention on **many CPUs**. [OSTEP Sec. 28.4]

### 6.3 Controlling interrupts

On a **single processor**, `lock()` = `DisableInterrupts()` and `unlock()` = `EnableInterrupts()`, so nothing can split the critical section. It is **simple**, but: every thread must be **trusted** with a privileged operation (a greedy or buggy program can monopolize the CPU or hang the system); it **fails on multiprocessors** (other CPUs still run); interrupts can be **lost** if disabled too long (a missed disk completion); and long disabled periods hurt responsiveness. It is used only **inside the OS**, which trusts itself. [OSTEP Sec. 28.5; Slides U2]

### 6.4 A failed attempt: a flag with loads and stores

```c
void lock(lock_t *m)   { while (m->flag == 1) ; m->flag = 1; }   // TEST, then SET
void unlock(lock_t *m) { m->flag = 0; }
```

Interleaving: T1 sees flag 0 and is interrupted before setting it; T2 sees flag 0, sets it, enters; T1 resumes and sets it too. **Both are inside**, so the lock is **not correct**. Waiting by checking the flag in a loop is **spin-waiting**, which wastes a whole time slice on one CPU because the owner cannot run. To test a design, **think like a malicious scheduler** that interrupts at the worst moment. (Dekker's and Peterson's algorithms use only loads and stores with `flag[2]` and `turn`, but fail on modern hardware with **relaxed memory consistency**.) [OSTEP Sec. 28.6-28.7]

### 6.5 Test-and-set spin lock

**Test-and-set** (atomic exchange; x86 `xchg`, SPARC `ldstub`) **returns the old value and stores a new value, atomically**:

```c
int TestAndSet(int *old_ptr, int new) { int old = *old_ptr; *old_ptr = new; return old; }
void lock(lock_t *l)   { while (TestAndSet(&l->flag, 1) == 1) ; }   // spin
void unlock(lock_t *l) { l->flag = 0; }
```

If the lock is free, TestAndSet returns 0 (the caller now holds it, flag is 1). If held, it returns 1 and the caller spins until the owner stores 0. When two threads try at once, the hardware **serializes** them: only one sees 0. On one CPU a spin lock needs a **preemptive scheduler**, or the spinner never yields. C11 offers `atomic_flag_test_and_set_explicit(&f, memory_order_acquire)` and `atomic_flag_clear_explicit(&f, memory_order_release)`; acquire/release ordering makes writes inside the critical section visible to the next owner. [OSTEP Sec. 28.7; Slides U2]

**Evaluation:** **correct**. **Not fair**: no FIFO order, so a thread can **starve**. **One CPU**: if the owner is preempted, each of the other **N - 1** threads may spin a whole time slice. **Many CPUs**: reasonable when threads ≈ CPUs and critical sections are short. Many spinners on one variable also cause **cache-coherence traffic**. A spin lock suits **very short** waits; a **blocking mutex** suits long waits but pays wake-up and context-switch cost. [OSTEP Sec. 28.8; Slides U2]

### 6.6 Compare-and-swap and LL/SC

**Compare-and-swap** (SPARC; compare-and-exchange on x86) writes `new` **only if** the value equals `expected`, and always returns the original value. The lock is `while (CompareAndSwap(&flag, 0, 1) == 1) ;`. As a spin lock it behaves like test-and-set, but CAS is **more powerful**: it detects that a value changed, so it supports **lock-free** algorithms, which must handle the **ABA** problem (value changes A → B → A unnoticed). Example: current 10, expected 10, new 20 → memory becomes 20; current 15, expected 10 → unchanged, CAS fails. In C11, `atomic_compare_exchange_strong_explicit` overwrites `expected` on failure, so reset it before retrying. [OSTEP Sec. 28.9; Slides U2]

**Load-linked / store-conditional** (MIPS, Alpha, PowerPC, ARM) is a pair: LL loads a value and sets a **reservation**; SC stores **only if no store to that address happened since the LL**, returning 1 on success, 0 on failure. Lock: spin while `LoadLinked(&flag) == 1`; then try `StoreConditional(&flag, 1)`; on failure retry. If T1 and T2 both LL a 0, only the first SC succeeds; the other fails because the flag changed, and retries. Short form: `while (LoadLinked(&flag) || !StoreConditional(&flag, 1)) ;`. [OSTEP Sec. 28.10]

| | CAS | LL/SC | Fetch-and-add |
|---|---|---|---|
| Action | Compare, conditionally replace | Load with reservation; conditional store | Add, return old value |
| Condition | Current == expected | No store since LL | None |
| Result | Original value | SC success (1) / failure (0) | Old value |
| Use | Locks, lock-free | Locks, lock-free | Counters, ticket lock |

### 6.7 Fetch-and-add and the ticket lock

**Fetch-and-add** atomically increments a value and returns the **old** value. The **ticket lock** (Mellor-Crummey and Scott) uses two counters: `lock()` takes `myturn = FetchAndAdd(&ticket)` and spins while `turn != myturn`; `unlock()` does `turn = turn + 1`. Every thread with a ticket **will** enter after those ahead of it: **FIFO order and progress for all**, unlike test-and-set. Waiters still **spin**. [OSTEP Sec. 28.11]

**Worked numerical 6.1.** ticket = turn = 0. T1, T2, T3 lock in order: they get 0, 1, 2; ticket becomes 3. T1 enters (turn 0); T2 and T3 spin. T1 unlocks → turn 1 → T2 enters; T2 unlocks → turn 2 → T3 enters; T3 unlocks → turn 3 = ticket → **free**. With a counter at 100, four fetch-and-adds return the unique values 100-103 in some order and leave 104. [Slides U2]

### 6.8 Too much spinning, and yield

Hardware locks work but waste CPU: if the owner is preempted, waiters spin uselessly. **Worked numerical 6.2:** 100 threads, one CPU, 10 ms slices, round-robin: the 99 waiters waste **99 × 10 ms = 990 ms**. **Hardware support alone cannot fix this; the OS must help.** [OSTEP Sec. 28.12]

First idea: `while (TestAndSet(&flag, 1) == 1) yield();`. `yield()` moves the caller from **running to ready**. With two threads it works well. With 100 threads each waiter still runs and yields, costing a **context switch** each, and **starvation** is still possible. [OSTEP Sec. 28.13]

### 6.9 Queues: sleeping instead of spinning

The lock must decide **who gets it next**, using a **queue** and OS calls. Solaris provides `park()` (sleep) and `unpark(threadID)` (wake). [OSTEP Sec. 28.14]

```c
void lock(lock_t *m) {
    while (TestAndSet(&m->guard, 1) == 1) ;   // spin briefly on guard
    if (m->flag == 0) { m->flag = 1; m->guard = 0; }
    else { queue_add(m->q, gettid()); m->guard = 0; park(); }
}
void unlock(lock_t *m) {
    while (TestAndSet(&m->guard, 1) == 1) ;
    if (queue_empty(m->q)) m->flag = 0;
    else unpark(queue_remove(m->q));          // flag stays 1: direct hand-off
    m->guard = 0;
}
```

`flag` is the real lock; `guard` is a small spin lock protecting `flag` and the queue, so spinning is limited to a few instructions. A waiter adds itself to the queue, **releases the guard before park()** (otherwise nobody could unlock) and sleeps. On unlock, the next waiter is woken and the lock is **handed directly** to it (flag stays 1), so the queue order prevents starvation. [OSTEP Sec. 28.14]

**Wakeup/waiting race** (the slides' **lost-wakeup problem**): a thread releases the guard but is interrupted before `park()`; the owner unlocks and calls `unpark()`; the thread then parks and may **sleep forever**. Solaris adds **`setpark()`**: called before releasing the guard, it makes a later `park()` return at once if an `unpark()` already happened. Another fix passes the guard into the kernel. [OSTEP Sec. 28.14; Slides U2]

**Priority inversion:** low-priority T1 holds a spin lock, high-priority T2 preempts it and spins forever, so the system hangs. With three threads it happens even without spin locks: T3 (high) waits for T1 (low), while T2 (middle) runs instead of T1. Fixes: avoid spin locks, **priority inheritance** (raise the holder's priority), or equal priorities. [OSTEP Sec. 28.14, aside]

### 6.10 Different OS, different support

The common strategy is an **atomic fast path in user space when uncontended, and kernel-assisted sleeping when contended**. **Linux futex**: each futex has a memory location and an **in-kernel queue**; `futex_wait(addr, expected)` sleeps **only if** `*addr == expected` (closing the wakeup race); `futex_wake(addr)` wakes one waiter. **Solaris**: park/unpark/setpark, with the queue in the lock library. **Windows**: the `CRITICAL_SECTION` object gives mutual exclusion among threads of one process, may spin briefly, then waits efficiently. [OSTEP Sec. 28.15; Slides U2]

The glibc (NPTL) futex mutex keeps **one integer**: **bit 31** = lock held (so a negative value means held) and the **other bits count the waiters**. Uncontended lock is one atomic bit test-and-set; uncontended unlock is one atomic add. Unlock adds `0x80000000`, which clears bit 31 and gives **0 only if there are no waiters**; otherwise it calls `futex_wake`. Example: held with 2 waiters = bit 31 set, low bits 2; after unlock the word is 2, so one waiter is woken. [OSTEP Sec. 28.15, Fig 28.10]

### 6.11 Two-phase locks

Spinning helps **if the lock is about to be released**. A **two-phase lock** first **spins for a while** (phase 1); if it still lacks the lock, it **sleeps** until the lock is free (phase 2). The idea dates to **Dahm locks** (early 1960s). The Linux futex lock is a two-phase lock that **spins once**; a generalization spins for a fixed time, then uses the futex to sleep. Short critical sections are served by the cheap spin; long ones by sleeping, which frees the CPU. It is a **hybrid**, and whether it wins depends on hardware, thread count and workload. [OSTEP Sec. 28.16; Slides U2]

An **adaptive mutex** adjusts at run time: it spins if the owner is **running on another CPU** (likely to finish soon) and blocks if the owner is **not running** or the wait grows; "adaptive" does not mean optimal. In summary, real locks combine **a powerful hardware instruction** with **OS support** (park/unpark, futex). [Slides U2; OSTEP Sec. 28.17]

| Lock | Correct | Fair | Waiting |
|---|---|---|---|
| Disable interrupts | 1 CPU only | - | none |
| Load/store flag | **No** | No | spin |
| TAS / CAS / LL-SC | Yes | No | spin |
| Ticket lock | Yes | **Yes (FIFO)** | spin |
| TAS + yield | Yes | No | yield |
| Queue + park/unpark | Yes | Yes | sleep |
| Futex / two-phase | Yes | implementation-dependent | spin, then sleep |

### Exam practice - Chapter 6

**Q1. State the lock evaluation criteria and evaluate disabling interrupts. [4+6]**

**Q2. Show why a flag lock fails; explain test-and-set with code and evaluate the spin lock. [4+6]**

**Q3. Explain CAS and LL/SC with lock code and compare them. [6+4]**

**Q4. Explain fetch-and-add and the ticket lock; trace three threads; why is it fairer? [4+4+2]**

**Q5. Why is hardware alone not enough? Explain yield and the park/unpark queue lock, including the wakeup race. [2+3+5]**

**Q6. Explain the Linux futex mutex. What is a two-phase lock and why use it? [6+4]**

---

# Appendix: Revision Notes

**Ch 1** OS = virtual machine | standard library (syscalls) | resource manager. Syscall: trap → kernel mode + handler; trap table at boot; number not address; return-from-trap. Themes: CPU (cpu.c), memory (mem.c, private VA + MMU), concurrency (counter++ = 3 instructions), persistence (shared files, journaling/COW). Hypervisor: OS for OSes, transparency, machine switch. Goals: abstraction, performance, protection/isolation, reliability, energy, security, mobility.

**Ch 2** Process = running program; state = address space, registers, PC, SP/FP, open files. Mechanism (how) vs policy (which). Creation: code + static data (eager/lazy), stack (argc/argv), heap, fds 0/1/2, main(). States: Run ⇄ Ready; Run → Blocked (I/O); Blocked → Ready. PCB: PID, state, context, memory, kernel stack, parent, files. Zombie until parent waits. Context switch: timer interrupt (hw saves user regs) → switch() (OS saves kernel regs to PCB, switches k-stack) → return-from-trap.

**Ch 3** fork: copy; parent gets child PID, child 0, failure -1; order nondeterministic; n forks → 2ⁿ processes. wait: child first. exec: replace program, same PID, no return on success. Shell: fork, change env (close 1, open file), exec, wait; pipes. fork shares open-file-table entry (offset).

**Ch 4** File = bytes + i-number; directory = (name, i-number). fd → open file table (offset, refcount) → inode. Hard link = same inode, count; symlink = path, can dangle. vsfs: S, i-bmap, d-bmap, inodes, data. Inode addr = start + i × size. Max size (12 + 1024 + 1024²) × 4 KB ≈ 4 GB. Crash: I[v2], B[v2], Db; fsck slow. Data journaling: TxB + contents → TxE (512 B) → checkpoint → free; redo replay. Ordered: data first, metadata only in journal; revoke records. LFS: segments, never in place, D = F/(1-F) × R × T; CR → imap → inode; cleaner + segment summary; hot/cold; two CRs, roll forward.

**Ch 5** Thread: own PC, registers, stack, TCB; shared address space. Race: load/add/store split → 50 → 51. Critical section, race, indeterminate, mutual exclusion. Requirements: mutual exclusion, progress, bounded waiting.

**Ch 6** Criteria: correctness, fairness, performance (0 / 1 CPU / many CPUs). Interrupts: trust, multi-CPU failure, lost interrupts. TAS: correct, unfair, needs preemption, N - 1 slices wasted. CAS: write if equal (lock-free, ABA). LL/SC: SC fails after intervening store. Ticket: FetchAndAdd, FIFO. Yield: run → ready, still starves. Queue: guard + flag + park/unpark, direct hand-off, setpark. Futex: wait-if-equal, wake; bit 31 + waiter count. Two-phase: spin then sleep; adaptive mutex.
