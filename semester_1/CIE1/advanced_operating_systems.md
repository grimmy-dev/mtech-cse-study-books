# Advanced Operating Systems - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MCE313IB (4 credits, 3:0:1)
**CIE 1 scope:** Unit I (complete) and Unit II up to Two-Phase Locks (the Unit 2 slide deck ends there).

## Sources

| Tag | Source | Type |
|---|---|---|
| [OSTEP Sec. x.y] | R. and A. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, v1.10 (2023), free online; `resources/advanced_operating_systems/OSTEP_Arpaci-Dusseau_v1.10.pdf` | Textbook |
| [U1 sN] | `AOS Unit1 updated.pptx`, slide N | Facilitator slides |
| [U2 sN] | `AOS unit 2.pptx`, slide N | Facilitator slides |

All figures are from OSTEP. The numericals are from OSTEP or worked from its numbers; the fork() outputs were checked by running the code.

## Contents

- Part I - Unit I
  - [1. What an operating system does](#1-what-an-operating-system-does) · [2. The process abstraction](#2-the-process-abstraction) · [3. The process API](#3-the-process-api-fork-wait-exec) · [4. File systems and persistence](#4-file-systems-and-persistence)
- Part II - Unit II
  - [5. Concurrency: the problem locks solve](#5-concurrency-the-problem-locks-solve) · [6. Locks](#6-locks)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

| Syllabus topic | Sec. | Depth | OSTEP |
|---|---|---|---|
| Virtualizing the CPU, virtualizing memory, concurrency, persistence | 1.3 | Core | Ch 2 |
| Design goals | 1.5 | Core | Sec. 2.5-2.6 |
| The process, process API, process creation, process states, data structures | 2 | Core | Ch 4, 6 |
| fork(), wait(), exec(), other parts of the API | 3 | Core | Ch 5 |
| File system abstractions | 4.1-4.3 | Core | Ch 39, 40 |
| Journaling | 4.4-4.5 | Core | Ch 42 |
| Log-structured file systems | 4.6 | Core | Ch 43 |
| Concurrency, race condition, critical section | 5 | Core | Ch 26, 27 |
| Locks: basic idea, Pthread locks, building and evaluating a lock | 6.1-6.2 | Core | Sec. 28.1-28.4 |
| Controlling interrupts, test-and-set, working spin lock, evaluating spin locks | 6.3-6.5 | Core | Sec. 28.5-28.8 |
| Compare-and-swap, LL/SC, fetch-and-add | 6.6-6.7 | Core | Sec. 28.9-28.11 |
| Using queues, different OS different support, two-phase locks | 6.8-6.11 | Core | Sec. 28.12-28.16 |
| Lock-based concurrent data structures, condition variables, semaphores | - | Not in CIE 1 | Ch 29-31 |

---

# Part I - Unit I

## 1. What an Operating System Does

> **Key idea:** the OS takes the physical CPU, memory and disk and turns each one into an easier, safer **virtual** version. Many programs can then share the machine as if each had its own.

### 1.1 The OS and its three roles

A running program does one thing: it **executes instructions**. The processor **fetches** an instruction from memory, **decodes** it and **executes** it, billions of times per second, until the program ends. This is the **Von Neumann model** of computing. [OSTEP Ch 2; U1 s2]

The **operating system (OS)** is the software that makes it easy to run many programs at once, lets programs share memory, and lets them use devices. [OSTEP Ch 2]

| Role | What it means | Source |
|---|---|---|
| **Virtual machine** | **virtualization**: the OS turns a physical resource (CPU, memory, disk) into a more general, easier **virtual** form of itself | OSTEP Ch 2; U1 s6 |
| **Standard library** | the OS exports a few hundred **system calls (APIs)** to run programs, allocate memory and access files and devices | OSTEP Ch 2; U1 s9 |
| **Resource manager** | the OS shares CPU, memory and disk among programs, efficiently or fairly | OSTEP Ch 2; U1 s10 |

The central question of the course is **how** the OS virtualizes resources (mechanisms, policies, hardware support). **Why** it does so is simple: it makes the system easier to use. [OSTEP Ch 2]

### 1.2 System calls, user mode and kernel mode

Early OSes were only **libraries**, and one program ran at a time under a human operator (**batch processing**). OS code is special because it controls devices: if any program could read any disk block, any program could read any file. The **system call** (first in the Atlas computer) solves this. It differs from a procedure call because it **jumps into the OS and raises the privilege level in one step**. [OSTEP Sec. 2.6]

| Mode | What code can do |
|---|---|
| **User mode** | restricted: no direct disk I/O, no access to arbitrary physical memory, no sending of network packets |
| **Kernel mode** | full access to the hardware; the OS runs here |

[OSTEP Sec. 6.2]

```
System call path                                                [OSTEP Sec. 6.2]
→ trap instruction:  hardware saves PC, flags, registers on the per-process
                     KERNEL STACK; switches to kernel mode; jumps to the trap handler
→ handler:           OS validates the system-call NUMBER and does the work
→ return-from-trap:  hardware restores the registers; switches back to user mode;
                     resumes the program after the trap

Safety rules
→ the OS installs the TRAP TABLE at boot (a privileged instruction)
→ user code passes only a system-call NUMBER, never a kernel address
→ open() looks like a C call because it IS a call into libc; the trap
  inside libc changes the privilege level
```

![Fig 1.1 - Limited direct execution protocol](img/aos_fig6_2.png)
*Fig. 1.1 - Limited direct execution protocol. Source: OSTEP Fig. 6.2.*

**How to read it:** time runs downward; the three columns are the OS (kernel mode), the hardware and the program (user mode). At boot the OS gives the hardware the trap-table address. To run a process, the OS sets up its memory and kernel stack and does a return-from-trap into user mode. When the program makes a system call, the hardware saves its registers and jumps into the OS handler; the OS returns with return-from-trap. At exit, the OS frees the process memory.

### 1.3 The four themes: CPU, memory, concurrency, persistence

**Virtualizing the CPU.** `cpu.c` spins for one second, prints its argument and repeats. Four copies on **one** CPU (`./cpu A & ./cpu B & ./cpu C & ./cpu D &`) print A B D C A B D C ..., and all four seem to run at once. The OS, with hardware help, gives the **illusion of many virtual CPUs**. Which program runs next is a **policy**; the ability to stop one program and start another is a **mechanism**. [OSTEP Sec. 2.1; U1 s11-12]

**Virtualizing memory.** Memory is an array of bytes; the program reads it on every load, store and instruction fetch. Two copies of `mem.c` each `malloc()` an integer, print its address and add 1 to it every second. Both print the **same address** 0x200000, yet each updates its own value. Each process has a **private virtual address space**, which the OS and the **MMU** map to different physical memory. So one process cannot affect another or the OS. (The two addresses match only because **address-space randomization** was off; it is a defence against stack-smashing attacks.) [OSTEP Sec. 2.2; U1 s14-17]

**Concurrency.** Two threads each run `counter++` N times on a shared counter. With N = 1000 the result is 2000. With N = 100,000 it is 143,012, then 137,298. `counter++` is **three instructions** (load, add, store) that do **not execute atomically**, so the threads interleave and lose updates. The problem first arose inside the OS; now every multi-threaded program has it. Sections 5 and 6 solve it. [OSTEP Sec. 2.3; U1 s18-19]

**Persistence.** DRAM is **volatile**: power loss or a crash erases it. So data must go to a hard disk or SSD, managed by the **file system**. Unlike CPU and memory, the OS does **not** give each program a private virtual disk, because users want to **share** files: an editor writes `main.c`, the compiler reads it, the shell runs the result. `io.c` calls `open()`, `write()` and `close()`. The file system decides where the data goes, records it in its structures, **delays writes** to batch them, and uses **journaling or copy-on-write** to survive crashes (Sec. 4). [OSTEP Sec. 2.4; U1 s20-22]

### 1.4 Virtualizing the whole machine: the hypervisor

A **virtual machine monitor (VMM)**, or **hypervisor**, sits between one or more OSes and the hardware. Each guest OS thinks it controls the machine; the VMM really does, and it multiplexes the OSes. It is "an OS for OSes", and its main goal is **transparency**. [OSTEP App. B.1-B.3; U1 s7]

- It uses **limited direct execution** like an OS. Instead of a context switch, it does a **machine switch** (it saves the whole machine state, including privileged state).
- It intercepts the privileged operations of the guest OS.
- Reasons to use it: **server consolidation** (fewer machines, lower cost); running another OS's applications on a desktop; **testing and debugging** on many OS versions; **isolation** between VMs; easy backup and cloning.

### 1.5 Design goals

| Goal | Meaning | Slide example [U1 s23-25] |
|---|---|---|
| **Abstraction** | a convenient, easy system; programs are written without knowledge of the hardware | - |
| **Performance** | minimize OS overhead in time (extra instructions) and space (memory, disk) | - |
| **Protection / isolation** | one process must not harm another or the OS; **isolation** is the key to protection | Chrome crashes, the calculator keeps working |
| **Reliability** | the OS must run non-stop; if it fails, every application fails | OS crash stops all applications |
| **Energy efficiency** | avoid unnecessary CPU and hardware activity | power saving on an idle laptop |
| **Security, mobility** | defend against malicious code; run on small devices | - |

[OSTEP Sec. 2.5]

**How the goals arose (history)** [OSTEP Sec. 2.6]:
1. **Libraries** first, with batch processing.
2. **Protection:** system calls with privilege levels.
3. **Multiprogramming** on minicomputers: the OS switched jobs while one waited for slow I/O. This forced **memory protection** and created **concurrency** problems from interrupts. UNIX (Thompson, Ritchie) simplified ideas from Multics.
4. Early PCs (DOS, early Mac OS) forgot protection and used **cooperative scheduling**: one stuck program hung the system. Mac OS X, Windows NT and Linux brought the ideas back.

---

## 2. The Process Abstraction

> **Key idea:** a process is a running program. The OS runs many of them on few CPUs by switching quickly between them (time sharing).

### 2.1 Process, time sharing, mechanism and policy

A **process is a running program**. The program on disk is lifeless bytes; the OS makes it run. A system seems to run hundreds of processes on a few CPUs through **time sharing**: run one process, stop it, run another. The cost is that each process runs more slowly. (Compare **space sharing**, where a resource is divided, as disk blocks are among files.) [OSTEP Ch 4; U1 s26-28]

| | Mechanism | Policy |
|---|---|---|
| answers | **how** to do something | **which** choice to make |
| example | **context switch** (how to stop one process and start another) | **scheduling policy** (which process runs next) |

Designers **separate policy from mechanism**, so a policy can change without a new mechanism: a form of **modularity**. [OSTEP Ch 4; U1 s29]

### 2.2 Machine state and the process API

A process is described by its **machine state**: [OSTEP Sec. 4.1; U1 s30-31]
- **Address space:** code, static data, heap, stack.
- **Registers**, including the **program counter (PC)**: the address of the next instruction.
- **Stack pointer and frame pointer:** they manage the stack of function calls, local variables, parameters and return addresses.
- **I/O information:** the files the process has open.

Every modern OS offers a process API with five parts: [OSTEP Sec. 4.2; U1 s32]

| Call group | Example |
|---|---|
| **Create** | type a shell command, click an icon |
| **Destroy** | kill a runaway process |
| **Wait** | wait for a process to stop |
| **Miscellaneous control** | suspend and resume |
| **Status** | how long it has run, its state |

### 2.3 Process creation

![Fig 2.1 - Loading a program](img/aos_fig4_1.png)
*Fig. 2.1 - Loading: from program to process. Source: OSTEP Fig. 4.1.*

**How to read it:** the program (code and static data) sits on the disk. The OS reads it into the **address space** of the new process in memory, where it also creates a heap and a stack. Then the CPU runs it.

```
Steps to create a process                                       [OSTEP Sec. 4.3; U1 s33-35]
1. load the CODE and STATIC DATA from the executable into the address space
2. allocate the STACK; put argc and argv on it
3. allocate a small HEAP for malloc() (it grows later)
4. set up I/O: in UNIX, file descriptors 0 (stdin), 1 (stdout), 2 (stderr)
5. jump to main(): the OS hands the CPU to the new process
```

| Eager loading | Lazy loading |
|---|---|
| early OSes: load the whole program before it runs | modern OSes: load pieces only when they are needed |
| slower start; may load unused parts | faster start; needs paging and swapping |

### 2.4 Process states

![Fig 2.2 - Process state transitions](img/aos_fig4_2.png)
*Fig. 2.2 - Process states. Source: OSTEP Fig. 4.2.*

**How to read it:** **Running** ⇄ **Ready** is controlled by the scheduler: "scheduled" moves Ready → Running, "descheduled" moves Running → Ready. A running process that **starts I/O** moves to **Blocked**. When the **I/O is done** it moves to Ready, not straight to Running. There is **no Blocked → Running** and **no Ready → Blocked** arrow. [OSTEP Sec. 4.4; U1 s36]

| State | Meaning |
|---|---|
| **Running** | executing instructions on a CPU |
| **Ready** | could run, but the OS chose another process |
| **Blocked** | waiting for an event (such as I/O completion) before it can run |

```
PROBLEM 2.1   (trace with I/O)                                  [OSTEP Sec. 4.4, Fig. 4.3-4.4]
P0 runs 3 ticks, then a 3-tick I/O, then runs 2 more ticks. P1 needs 5 ticks.
Find the total time and CPU use with and without switching on I/O.

→ Switch on I/O:   P0 runs 1-3;  P1 runs 4-8 (P0 blocked 4-6, ready 7-8);  P0 runs 9-10
                    total 10 ticks, CPU busy 10/10 = 100%
→ No switching:    P0 1-3;  CPU idle 4-6;  P0 7-8;  P1 9-13
                    total 13 ticks, CPU busy 10/13 = 76.9%

Answer   the Blocked state lets the OS overlap I/O with computation.
Note     the OS made two decisions: run P1 while P0 waits (better use of the
         CPU), and NOT switch back to P0 when its I/O finished (a scheduler
         policy choice).                                        [U1 s37-38]
```

### 2.5 Process data structures

The OS keeps a **process list** (task list): the ready processes, the running one, and the blocked ones, so it can wake the right process when its I/O completes. [OSTEP Sec. 4.5; U1 s39]

Each entry is a **Process Control Block (PCB)** (process descriptor), a C structure:

| PCB field | Purpose [U1 s41] |
|---|---|
| Process ID (PID) | unique identity |
| Process state | ready, running, blocked (and the states below) |
| Program counter, CPU registers | the **saved register context** for a context switch |
| Memory information | address-space details |
| Scheduling information | priority and other scheduling data |
| I/O information | open files, I/O status |
| (xv6) kernel stack, parent, current directory | used by the kernel |

The xv6 `struct proc` has these states: `UNUSED, EMBRYO, SLEEPING, RUNNABLE, RUNNING, ZOMBIE`. [OSTEP Sec. 4.5]
- **EMBRYO:** the initial state while the process is being created.
- **ZOMBIE:** the process has exited but is not yet cleaned up. The parent reads its **return code** (0 usually means success) with `wait()`, and then the OS frees the PCB.

### 2.6 How the OS switches processes: limited direct execution

The OS runs a program **directly on the CPU** for speed, but with limits: **limited direct execution (LDE)**. Two problems arise. [OSTEP Sec. 6.1-6.3]

| Problem | Solution |
|---|---|
| **Restricted operations** (I/O, memory access) | user/kernel mode, system calls and the trap table (Sec. 1.2) |
| **Regaining control** of the CPU | cooperative: wait for a system call or an illegal operation; **non-cooperative: timer interrupt** |

- **Cooperative** (early Mac OS, Xerox Alto): the OS waits for system calls, `yield`, or illegal operations. A process in an infinite loop forces a **reboot**.
- **Non-cooperative:** at boot the OS installs a timer-interrupt handler and starts the timer (both privileged). Every few milliseconds the hardware interrupts the process, saves its state, and runs the OS handler.

![Fig 2.3 - LDE with a timer interrupt](img/aos_fig6_3.png)
*Fig. 2.3 - Limited direct execution with a timer interrupt. Source: OSTEP Fig. 6.3.*

**How to read it:** process A runs in user mode. The **timer interrupt** makes the hardware save A's user registers on **A's kernel stack** and enter the OS. The OS decides to switch: its `switch()` routine saves A's **kernel** registers into A's PCB, restores B's from B's PCB, and changes to **B's kernel stack**. The return-from-trap now restores B's user registers, so **process B** resumes.

```
Context switch: two register saves                              [OSTEP Sec. 6.3]
→ on the timer interrupt: HARDWARE saves the USER registers on the kernel stack
→ in switch():            OS saves the KERNEL registers into the PCB (xv6 struct context)
                          and switches to the next process's kernel stack
→ return-from-trap resumes a DIFFERENT process
```

```
PROBLEM 2.2   (context-switch overhead)                         [OSTEP Sec. 6.3, aside]
1996 measurements: system call ≈ 4 µs, context switch ≈ 6 µs.
What fraction of CPU time do switches use at a 10 ms and a 1 ms time slice?

→ 10 ms slice:  6 µs / 10,000 µs = 0.0006 = 0.06%
→  1 ms slice:  6 µs /  1,000 µs = 0.006  = 0.6%
Note     modern systems switch in under a microsecond.
```

```
SCENARIO 2.1   (one browser tab hangs)                          [OSTEP Ch 4, 6]
A video tab in a browser enters an infinite loop, but the other tabs and the
music player keep working, and the user can still close the bad tab.

→ each tab runs as its own PROCESS with its own address space (isolation),
  so the loop cannot overwrite the other tabs' memory
→ the TIMER INTERRUPT returns control to the OS every few ms even though the
  looping process never makes a system call (non-cooperative LDE)
→ the scheduler keeps switching: Running ⇄ Ready for every process
→ closing the tab = the OS kills the process; its PCB is cleaned up when the
  parent browser collects its status (zombie → freed)
```

---

## 3. The Process API: fork(), wait(), exec()

> **Key idea:** UNIX makes a process in two steps: fork() copies the caller, exec() replaces the copy's program. The gap between the two lets the shell set up redirection and pipes.

### 3.1 fork()

`fork()` creates a new process that is an **almost exact copy of the caller**. [OSTEP Sec. 5.1; U1 s42-44]
- **Both** processes **return from fork()**. The child does **not** start at `main()`, so a "hello" printed before `fork()` appears once.
- The child has its **own copy** of the address space, registers and PC.
- The **return value** differs: the parent gets the **child's PID** (> 0); the child gets **0**; on failure the parent gets **−1** and no child exists.
- Both processes are runnable, so the **scheduler** decides which runs first: the output order is **not deterministic**.

```c
int rc = fork();
if (rc < 0)       { fprintf(stderr, "fork failed\n"); exit(1); }        // failure
else if (rc == 0) { printf("child (pid:%d)\n", (int) getpid()); }       // child
else              { printf("parent of %d (pid:%d)\n", rc, (int) getpid()); }  // parent
```

### 3.2 wait()

`wait()` (or `waitpid()`) makes the parent **block until a child exits**; it returns the child's PID. With `wait()` in the parent's branch, the **child always prints first** in the normal case: if the child runs first, it prints first; if the parent runs first, it blocks in `wait()` until the child exits. (The man page lists a few cases where `wait()` returns earlier.) [OSTEP Sec. 5.2; U1 s45-46]

### 3.3 exec()

`exec()` runs a **different program**. Given an executable name and arguments, it: [OSTEP Sec. 5.3; U1 s47-48]
1. **loads** the new code and static data,
2. **overwrites** the current code segment and static data,
3. **re-initializes** the heap and stack,
4. passes the arguments as `argv`.

It does **not create a process**: the **PID stays the same**, and a **successful exec() never returns**, so code after it never runs. Linux has six variants: `execl, execlp, execle, execv, execvp, execvpe`. In OSTEP's p3.c the child calls `execvp("wc", ...)`, and the output `29 107 1030 p3.c` appears between the child line and the parent line.

| fork() | exec() |
|---|---|
| creates a new process with a new PID | replaces the program; same PID |
| returns twice (parent and child) | returns only on failure |
| both processes continue | the old program does not continue |

### 3.4 Why fork() and exec() are separate

The split lets the **shell run code after fork() and before exec()**, to change the environment of the new program. [OSTEP Sec. 5.4]

```
Shell loop
→ print prompt;  read command
→ fork()
→ child:  set up the environment (redirection, pipes);  exec(command)
→ parent: wait() for the child;  repeat

Redirection:  wc p3.c > newfile.txt
→ child: close(STDOUT_FILENO)                 descriptor 1 is now free
→ child: open("newfile.txt", ...)             UNIX gives the LOWEST free descriptor → 1
→ child: exec("wc", ...)                      open descriptors SURVIVE exec()
→ wc writes to descriptor 1, which is now the file

Pipe:  grep -o foo file | wc -l
→ pipe() connects the output of one process to the input of another
  through an in-kernel queue
```

All this works **without changing the programs being run**. (A 2019 paper argues for simpler APIs such as `spawn()`.) [OSTEP Sec. 5.4, 5.7]

### 3.5 fork() and open files; other API calls

Each process has a private **descriptor array**. Each descriptor points to an entry in the system-wide **open file table**, which holds the **current offset**, a **reference count** and a pointer to the inode. [OSTEP Sec. 39.6]

![Fig 3.1 - Shared open file table entry](img/aos_fig39_3.png)
*Fig. 3.1 - Parent and child share one open-file-table entry after fork(). Source: OSTEP Fig. 39.3.*

**How to read it:** descriptor 3 of the parent and descriptor 3 of the child point to the **same** entry: refcnt 2, offset 10, inode 1000. So when the child calls `lseek(fd, 10, SEEK_SET)`, the parent also sees **offset 10**. The entry is freed only when both close the file. `dup()` / `dup2()` also create a second descriptor for the same entry.

| Call | Purpose [OSTEP Sec. 5.5-5.6; U1 s49] |
|---|---|
| `getpid()` | return the caller's PID |
| `exit(status)` | end the process with a status |
| `waitpid(pid, ...)` | wait for a specific child |
| `kill(pid, sig)` | send a **signal** |
| `signal(sig, handler)` | install a signal handler |

- Control-C sends **SIGINT** (terminate). Control-Z sends **SIGTSTP** (pause; resume with `fg`). Signals can go to whole **process groups**.
- A **user** can control only their own processes. The **superuser (root)** can control all and should be used rarely.
- Tools: `ps`, `top`, `kill`, `killall`.

### 3.6 fork() numericals

```
PROBLEM 3.1   (fork in a loop)
for (i = 0; i < 3; i++) fork();  printf("hi\n");

Rule     each fork doubles the processes: n forks → 2ⁿ processes, 2ⁿ − 1 children
         start          P
         after fork 1   P                C1
         after fork 2   P       C2       C1       C3
         after fork 3   P  C4   C2  C6   C1  C5   C3  C7
Answer   2³ = 8 lines of "hi", 7 children
```

```
PROBLEM 3.2   (fork in a branch)
if (fork() == 0) fork();  printf("X\n");

→ first fork: parent P, child C
→ only C (fork returned 0) forks again → child D
Answer   P, C, D print → 3 lines
```

```
PROBLEM 3.3   (short-circuit)
fork();  fork() && fork();  printf("Z\n");

→ line 1: 2 processes
→ line 2 in each: the parent of the 2nd fork (non-zero) runs the 3rd fork;
  the child (0) skips it because && short-circuits → each becomes 3
Answer   2 × 3 = 6 lines
```

```
PROBLEM 3.4   (private copy and buffered output)
→ x = 10; fork(); the child does x += 5:   child prints 15, parent prints 10
  (each process has its own copy of x)
→ printf("A"); fork(); printf("B\n");   with output to a pipe:
  "AB" is printed TWICE: the unflushed "A" is in the stdio buffer in user
  memory, and fork() copies that buffer. fflush(stdout) before fork()
  prints "A" once.
```

```
SCENARIO 3.1   (what a shell does for "sort data.txt > out.txt")  [OSTEP Sec. 5.4]
→ the shell fork()s: the child is a copy of the shell
→ in the child: close(1) (stdout), then open("out.txt") → gets descriptor 1,
  the lowest free number
→ the child exec()s "sort data.txt": the shell code is replaced, but open
  descriptors survive, so sort writes to out.txt without knowing it
→ the parent shell wait()s for the child, then prints the next prompt
Why two calls   the gap between fork() and exec() is where the shell changes
                the child's environment; one "spawn" call would not allow this
```

---

## 4. File Systems and Persistence

> **Key idea:** a file system keeps named bytes on disk. It must stay consistent if power fails in the middle of an update (journaling), and it can be made fast for writes by never overwriting in place (LFS).

### 4.1 Files and directories

A **file** is a **linear array of bytes** with a low-level name, its **inode number (i-number)**. The OS does not interpret the contents. A **directory** also has an i-number; its contents are a list of **(name, i-number)** pairs. An entry can point to a file or to another directory, which forms a **directory tree** from the **root** `/`. [OSTEP Sec. 39.1; U1 s50]

![Fig 4.1 - Directory tree](img/aos_fig39_1.png)
*Fig. 4.1 - An example directory tree. Source: OSTEP Fig. 39.1.*

**How to read it:** the root `/` holds the directories foo and bar. Files are named by their **absolute pathname**, such as `/foo/bar.txt` and `/bar/foo/bar.txt`. The same name (bar.txt) can occur in different directories, because the full path differs. Suffixes like `.c` are only **conventions**. UNIX names almost everything (devices, pipes, processes) through the file system.

When an application saves `notes.txt`, it asks the OS to create or open the file; the file system finds free space, writes the data to the device, and updates the metadata. [U1 s51]

### 4.2 The file system interface

```
open("foo", O_CREAT | O_WRONLY | O_TRUNC, S_IRUSR | S_IWUSR)
    → create if absent, open for writing, truncate to 0 bytes; returns a FILE DESCRIPTOR
read(fd, buf, size)      → returns bytes read; 0 means END OF FILE
write(fd, buf, size)     → returns bytes written (normally only buffered in memory)
lseek(fd, offset, whence)→ set the current offset (SEEK_SET, SEEK_CUR, SEEK_END)
fsync(fd)                → force the file's dirty data to disk
rename(old, new)         → atomic with respect to crashes
```

[OSTEP Sec. 39.3-39.8]

- A **file descriptor** is a small integer, **private per process**. It acts as a **capability** to read or write. The first `open()` returns **3**, because **0, 1, 2** are already open.
- The OS keeps a **current offset** for each open file in `struct file`, part of the **open file table**. A read or write of N bytes adds N. **lseek() does not move the disk head**; it only changes a variable in memory. Opening the same file twice gives **two independent entries** with separate offsets.
- `write()` only buffers the data (for 5-30 s). `fsync()` forces it out (sometimes the directory needs `fsync()` too).
- Safe file update by an editor: write `foo.txt.tmp` → `fsync()` → `close()` → `rename("foo.txt.tmp", "foo.txt")`.

```
PROBLEM 4.1   (offsets)                                         [OSTEP Sec. 39.5]
300-byte file. open, then read(fd, buf, 100) four times, then
lseek(fd, 200, SEEK_SET), then read(fd, buf, 50).

→ open                     returns 3        offset 0
→ read 100                 returns 100      offset 100
→ read 100                 returns 100      offset 200
→ read 100                 returns 100      offset 300
→ read 100                 returns 0 (EOF)  offset 300
→ lseek(fd, 200, SEEK_SET) returns 200      offset 200
→ read 50                  returns 50       offset 250
```

**Metadata** (data about a file) comes from `stat()`: inode number, mode, **link count**, owner, size, blocks, and access, modify and change times. It is stored in the **inode**. [OSTEP Sec. 39.9-39.13]

**Directories:** `mkdir()` creates one with the entries **"."** (itself) and **".."** (its parent). Programs **cannot write a directory directly**. `opendir()`, `readdir()`, `closedir()` read entries. `rmdir()` works only on an **empty** directory.

| | Hard link (`ln`) | Symbolic link (`ln -s`) |
|---|---|---|
| what it is | another **name** for the **same inode** | a **third file type** whose **data is the target's pathname** |
| link count | increases | unchanged |
| to a directory / another file system | no | **yes** |
| target removed | data stays while count > 0 | link **dangles** |

[OSTEP Sec. 39.14-39.15]

Creating a file = making an inode + **linking** a name to it. So removal is `unlink()`: it removes one name and **decrements the link count**; the inode and blocks are freed **only when the count reaches 0**.

```
PROBLEM 4.2   (link count)                                      [OSTEP Sec. 39.14]
→ create file               count 1
→ ln file file2             count 2
→ ln file2 file3            count 3
→ rm file                   count 2
→ rm file2                  count 1
→ rm file3                  count 0 → inode and data blocks freed
```

**Permissions** `-rw-r--r--`: the file type, then read/write/execute for **owner, group, other**. In octal r = 4, w = 2, x = 1, so `chmod 600` = `rw-------`. For a directory, x lets a user `cd` into it and (with w) create files. AFS uses **access control lists**. `mkfs` writes an empty file system to a partition; `mount` attaches it at a **mount point**, so many file systems form one tree. [OSTEP Sec. 39.16-39.17]

### 4.3 Inside a simple file system (vsfs)

![Fig 4.2 - vsfs layout](img/aos_vsfs.png)
*Fig. 4.2 - Layout of the very simple file system on 64 blocks. Source: OSTEP Sec. 40.2.*

**How to read it:** block 0 is the **superblock (S)**; block 1 the **inode bitmap (i)**; block 2 the **data bitmap (d)**; blocks 3-7 the **inode table**; blocks 8-63 the **data region (D)**.

| Part | Content |
|---|---|
| **Superblock** | number of inodes and data blocks, start of the inode table, a magic number; read at mount |
| **Inode bitmap, data bitmap** | one bit per inode / data block; 0 = free |
| **Inode table** | 5 blocks × 16 inodes of 256 B = **80 inodes = maximum number of files** |
| **Data region** | 56 blocks of 4 KB for user data |

[OSTEP Sec. 40.2]

**Inode** = **index node**; the i-number indexes the inode array. It holds the type, size, owner, permissions, times, link count and **pointers to the data blocks**. [OSTEP Sec. 40.3]

```
Inode location                                                  [OSTEP Sec. 40.3]
inode address = inode-table start + i-number × inode size
block number  = (i-number × inode size) / block size
sector        = (block × block size + inode-table start) / sector size
```

| Symbol | Meaning |
|---|---|
| i-number | index of the inode in the inode table |
| inode size | bytes per inode (256 B in vsfs) |
| sector size | 512 B on a classic disk |

```
PROBLEM 4.3   (find an inode on disk)                           [OSTEP Sec. 40.3]
Inode table starts at 12 KB; inodes are 256 B; blocks 4 KB; sectors 512 B.

→ inode 32:  offset 32 × 256 = 8 KB → address 12 + 8 = 20 KB
             sector = 20 × 1024 / 512 = 40
→ inode 50:  block = (50 × 256) / 4096 = 3 (integer part)
             sector = (3 × 4096 + 12,288) / 512 = 48
```

**Multi-level index:** a few **direct** pointers, then **single**, **double** and **triple indirect** pointers (blocks full of pointers). It is an imbalanced tree on purpose, because **most files are small** (about 2 KB is most common). Alternatives: **extents** (pointer + length; XFS, ext4) and **linked allocation** (the FAT file system). [OSTEP Sec. 40.3]

```
PROBLEM 4.4   (maximum file size)                               [OSTEP Sec. 40.3]
4 KB blocks, 4-byte pointers → 4096 / 4 = 1024 pointers per block.

→ 12 direct:                    12 × 4 KB                        = 48 KB
→ + single indirect:            (12 + 1024) × 4 KB               = 4144 KB
→ + double indirect:            (12 + 1024 + 1024²) × 4 KB       ≈ 4 GB
→ + triple indirect:            + 1024³ × 4 KB                   ≈ 4 TB
```

**Access paths** [OSTEP Sec. 40.6-40.7]:
- `open("/foo/bar")` walks from the root (i-number **2**): root inode, root data, foo inode, foo data, bar inode = **5 reads**.
- Each `read()` = read inode + read data + write inode (access time) = **3 I/Os**. **Bitmaps are not read** for reads.
- Creating `/foo/bar` = **10 I/Os**. Each allocating `write()` = **5 I/Os** (read and write the data bitmap, read and write the inode, write the data).

```
PROBLEM 4.5   (I/O count)                                       [OSTEP Sec. 40.6-40.7]
→ open + read a 3-block file:     5 + 3 × 3 = 14 I/Os
→ create + write 3 blocks:        10 + 3 × 5 = 25 I/Os
Note     caching in memory hides much of this cost.
```

### 4.4 The crash-consistency problem and fsck

Appending one data block changes **three** blocks: the inode **I[v2]** (size 2, pointer to block 5), the data bitmap **B[v2]**, and the data **Db**. The disk writes one block at a time, so a crash can leave only some of them written. [OSTEP Sec. 42.1]

| Written before the crash | Result |
|---|---|
| Db only | consistent, but the new data is lost |
| I[v2] only | inode points to **garbage**; inode and bitmap disagree |
| B[v2] only | bitmap and inode disagree; a **space leak** (block 5 never used) |
| I[v2] + B[v2] | metadata consistent, but the file reads **garbage** |
| I[v2] + Db | inode and old bitmap disagree |
| B[v2] + Db | inconsistent; nobody knows which file owns block 5 |

The goal: move the file system **atomically** from one consistent state to the next.

**fsck** runs at boot, before mount. It checks the **superblock**; rebuilds the **bitmaps** from the inodes (it trusts the inodes); checks each **inode's state**; recounts **link counts** by walking the tree (orphans go to `lost+found`); resolves **duplicate** pointers; clears **bad** pointers; and checks **directories** ("." and ".." first). [OSTEP Sec. 42.2]

> **Trap:** fsck cannot detect garbage data (a consistent file can still hold garbage), and it is **too slow**: it scans the whole disk to repair a few blocks.

### 4.5 Journaling (write-ahead logging)

**Idea:** before overwriting structures in place, first write a **note describing the update** to a **journal** (log). After a crash, read the note and redo the update. Used by ext3/ext4, JFS, XFS and NTFS. [OSTEP Sec. 42.3; U1 s52]

![Fig 4.3 - ext3 layout](img/aos_ext3.png)
*Fig. 4.3 - ext3 = ext2 block groups plus a journal. Source: OSTEP Sec. 42.3.*

**How to read it:** after the superblock comes the **journal**, then the block groups (each with its own bitmaps, inodes and data) as in ext2.

![Fig 4.4 - Data journaling transaction](img/aos_txdata.png)
*Fig. 4.4 - One transaction in the journal. Source: OSTEP Sec. 42.3.*

**How to read it:** the transaction is **TxB** (transaction begin: final block addresses and a transaction ID), the new contents I[v2], B[v2], Db, and **TxE** (transaction end). Storing exact block contents is **physical logging**; storing a compact description would be **logical logging**.

```
Data journaling protocol                                        [OSTEP Sec. 42.3]
1. Journal write:   write TxB and the block contents to the log; wait
2. Journal commit:  write TxE (one 512-byte sector → atomic); wait
3. Checkpoint:      write the blocks to their FINAL places
4. Free:            mark the transaction free in the journal superblock

Recovery (redo logging)
→ crash before the commit is complete:  skip the update (it never happened)
→ crash after the commit:               REPLAY the committed transactions
→ crash during the checkpoint:          harmless; replay rewrites the blocks
```

> **Trap:** do **not** write all five blocks at once. The disk may write TxB, I[v2], B[v2], TxE and lose Db, which leaves a valid-looking transaction with garbage data. So TxE goes **only after** the rest is on disk. (ext4 adds a **transaction checksum**, so the whole transaction can be written at once.)

**Batching and the circular log:** updates are **batched** into one global transaction (for example every 5 s). The journal is a **circular log**; its superblock marks the transactions that are not yet checkpointed. [OSTEP Sec. 42.3]

![Fig 4.5 - Circular journal](img/aos_journal_circ.png)
*Fig. 4.5 - The journal superblock and transactions Tx1, Tx2, ... in a circular log. Source: OSTEP Sec. 42.3.*

**How to read it:** the journal is a fixed region that starts with a **journal superblock** and then holds transactions Tx1, Tx2, ... in order. When the end is reached, new transactions wrap round to the start; the superblock records which transactions are not yet checkpointed, so their space is not reused too early.

**Ordered (metadata) journaling** avoids writing the data twice. Only TxB, I[v2], B[v2], TxE go to the journal; **Db is written first**, straight to its final place. [OSTEP Sec. 42.3]

```
Ordered journaling protocol
1. Data write:                write Db to its final location
2. Journal metadata write:    TxB + I[v2] + B[v2]
3. Journal commit:            TxE, only after 1 and 2 complete
4. Checkpoint metadata
5. Free
Rule   write the POINTED-TO object before the object that points to it
       (otherwise replay could make the inode point to garbage)
```

![Fig 4.6 - Metadata journaling timeline](img/aos_fig42_2.png)
*Fig. 4.6 - Metadata journaling timeline. Source: OSTEP Fig. 42.2.*

**How to read it:** time runs downward. TxB, the metadata and the data are issued together; TxE is issued only after all three complete; the checkpoint of the metadata comes last.

ext3 offers data, ordered and unordered modes; NTFS and XFS use metadata journaling.

```
PROBLEM 4.6   (block writes for one append)                     [OSTEP Sec. 42.3]
→ no journal:          I[v2] + B[v2] + Db                          = 3
→ data journaling:     5 journal (TxB, I, B, Db, TxE) + 3 checkpoint = 8
→ ordered journaling:  Db once + 4 journal (TxB, I, B, TxE) + 2 checkpoint = 7
```

**Block reuse:** a deleted directory block can be reused for a new file's (unjournaled) data; replay of the old directory data would then overwrite it. ext3 writes a **revoke record**, and recovery never replays revoked blocks. Other approaches to crash consistency: **soft updates** (careful write ordering), **copy-on-write** (ZFS, LFS), **backpointer-based consistency**, **optimistic crash consistency**. Journaling cuts recovery time from **O(disk size)** to **O(log size)**. [OSTEP Sec. 42.3-42.5]

### 4.6 Log-structured file systems (LFS)

**Motivation** (Rosenblum and Ousterhout) [OSTEP Ch 43; U1 s53-55]:
- **Memory grows**, so more reads hit the cache, and disk traffic becomes mostly **writes**.
- **Sequential I/O** is far faster than random I/O.
- A traditional file system (FFS) needs many small writes to create one file.
- File systems are not **RAID-aware** (the small-write problem).

**Idea:** LFS **buffers all updates, including metadata, in an in-memory segment** and writes the full segment **sequentially to free space**. It **never overwrites in place**.

```
Disk I/O time                                                   [OSTEP Sec. 37.4]
T(I/O) = T(seek) + T(rotation) + T(transfer)
R(I/O) = size of transfer / T(I/O)
```

```
PROBLEM 4.7   (why sequential)                                  [OSTEP Sec. 37.4]
Cheetah 15K.5: seek 4 ms; 15,000 RPM; transfer 125 MB/s.

→ one rotation = 60 s / 15,000 = 4 ms;  average rotation = 2 ms
→ random 4 KB:     4 + 2 + ~0.03 ms ≈ 6 ms  → 4 KB / 6 ms ≈ 0.66 MB/s
→ sequential 100 MB: 6 ms + 800 ms ≈ 806 ms → ≈ 125 MB/s
Answer   sequential is about 200 times faster
```

![Fig 4.7 - LFS segment](img/aos_lfs_segment.png)
*Fig. 4.7 - LFS writes data blocks and their inode together in one segment. Source: OSTEP Ch 43.*

**How to read it:** the data blocks D(j,0) to D(j,3) of file j are at A0-A3, followed by inode j, whose pointers b[0]-b[3] point back to A0-A3. A second update (D(k,0) and inode k) follows right after. Everything goes to the disk in one large sequential write.

Sequential order alone is not enough: between two small writes the disk rotates. So LFS uses **write buffering** into large **segments**. [OSTEP Sec. 43.2-43.3]

```
How much to buffer                                              [OSTEP Sec. 43.3]
R(eff) = D / (T(pos) + D / R(peak))        want R(eff) = F × R(peak)

        D = F / (1 − F) × R(peak) × T(pos)
```

| Symbol | Name | Meaning |
|---|---|---|
| D | buffer size | MB written per segment |
| T(pos) | positioning time | seek + rotation before each write |
| R(peak) | peak rate | disk transfer rate, MB/s |
| R(eff) | effective rate | rate actually achieved |
| F | fraction | target fraction of the peak rate (0 < F < 1) |

```
PROBLEM 4.8   (segment size)                                    [OSTEP Sec. 43.3]
T(pos) = 10 ms = 0.01 s,  R(peak) = 100 MB/s.

→ F = 0.90:  D = 0.90 / 0.10 × 100 × 0.01 =  9 MB
→ F = 0.95:  D = 0.95 / 0.05 × 100 × 0.01 = 19 MB
→ F = 0.99:  D = 0.99 / 0.01 × 100 × 0.01 = 99 MB
Answer   each step closer to the peak needs a much larger buffer
```

**Finding inodes** [OSTEP Sec. 43.4-43.8]: inodes now **move** with every write, so LFS adds the **inode map (imap)**: i-number → address of the latest inode.
- Imap chunks are written **inside the segments**, next to the data.
- A fixed **checkpoint region (CR)** points to the latest imap chunks; it is updated about every **30 s**.
- To read: CR → **cache the whole imap in memory** → inode → data. Reads then cost about the same as in a normal file system.
- Directories store **i-numbers**, not inode addresses. A moved inode changes only the imap, so the parent directory need not change: this avoids the **recursive update problem**.

![Fig 4.8 - Checkpoint region and imap](img/aos_lfs_cr.png)
*Fig. 4.8 - The checkpoint region points to the imap; the imap points to the inode. Source: OSTEP Sec. 43.6.*

**How to read it:** at address 0 the CR holds the address A2 of the imap chunk. The imap entry m[k] gives A1, the address of inode k; the inode pointer b[0] gives A0, the data block D.

**Garbage collection** [OSTEP Sec. 43.9-43.11]: old versions of blocks become **garbage**. (Overwriting block 0 leaves the old data and the old inode dead; appending leaves only the old inode dead.)
- **Mechanism:** the **cleaner** works **segment by segment**: read M segments, write their live blocks into N < M new segments, free the M old ones.
- **Liveness:** the **segment summary block** records (inode N, offset T) for each block at address A. The block is live if, after looking up N in the imap, `inode[T] == A`. **Version numbers** make this check faster.
- **Policy:** clean when idle or when the disk is full; clean **cold** segments sooner and **hot** segments later.

**Crash recovery** [OSTEP Sec. 43.12-43.13]: there are two CRs at the two ends of the disk, written alternately, with a timestamp in the header and in the last block. Use the latest CR whose two **timestamps match**. Then **roll forward** from the end of the log to recover recent segments. LFS is **copy-on-write** (shadow paging); its ideas live on in **WAFL** (snapshots), **ZFS**, **btrfs** and flash SSDs.

| | Journaling | LFS |
|---|---|---|
| goal | crash consistency, fast recovery | write performance |
| updates | journal, then **in place** | **never in place**; log only |
| finding inodes | fixed inode table | imap via the checkpoint region |
| extra cost | journal writes (data twice in data mode) | cleaning segments |
| recovery | replay committed transactions | latest valid CR + roll forward |

```
SCENARIO 4.1   (power cut while saving)                         [OSTEP Ch 42-43]
A laptop loses power while an editor is appending a block to a file.

→ no journal: inode, bitmap and data block may be partly written → fsck must
  scan the whole disk at boot; garbage or a space leak is possible
→ ordered journaling (ext3/ext4 default): data block written first, then the
  metadata transaction, then TxE. A crash before TxE → the update is skipped;
  after TxE → replayed. The file is never left pointing to garbage
→ the editor's safe-save pattern adds: write foo.tmp → fsync() → rename()
  (rename is atomic), so the user sees either the old or the new file
```

---

# Part II - Unit II (up to Two-Phase Locks)

## 5. Concurrency: The Problem Locks Solve

> **Key idea:** threads share memory. If two threads update shared data at the same time, an update can be lost. We must make the update behave as one indivisible step.

### 5.1 Threads, concurrency and parallelism

A multi-threaded program has **more than one point of execution** (several PCs). Each **thread** is like a process, except that **threads share one address space**. [OSTEP Ch 26]
- Each thread has its own **PC, registers and stack** (thread-local storage).
- Its state is saved in a **thread control block (TCB)**, as a process's state is saved in a PCB.
- A thread switch is a context switch **without changing the address space** (no page-table switch).

![Fig 5.1 - Single- and multi-threaded address spaces](img/aos_fig26_1.png)
*Fig. 5.1 - Single-threaded and multi-threaded address spaces. Source: OSTEP Fig. 26.1.*

**How to read it:** left, one process with code, heap, free space and **one stack** at the bottom. Right, two threads in the **same** address space: they share code and heap, but each has its **own stack**, Stack (1) and Stack (2). The free space is now split, and a deep recursion in one thread can run into the other stack.

| Concurrency | Parallelism |
|---|---|
| several tasks whose progress **overlaps in time** | tasks run **at the same instant** on several cores |
| possible on one core (interleaving) | needs several cores |

[U2 s4-5] Concurrency can exist without parallelism.

**Why OSes use concurrency** [U2 s6]: **responsiveness** (an interactive program keeps responding while work continues), **resource utilization** (run another task while one waits for I/O), **throughput**, **multicore performance**, **scalability**. OSTEP gives the two main reasons for threads: **parallelism** (split work across CPUs) and **avoiding blocking on slow I/O** (one thread waits, another computes), as in web servers and DBMSs. Processes suit separate tasks; threads suit tasks that share data. [OSTEP Sec. 26.1]

```
Thread API                                                      [OSTEP Sec. 26.2, 27.1-27.2]
pthread_create(&t, attr, start_routine, arg)   start a thread in start_routine(arg)
pthread_join(t, &ret)                          wait for t and collect its return value
→ void * argument and return type allow any data
→ NEVER return a pointer to the thread's own stack (it is freed at exit)
→ the scheduler decides the order: a thread created first may run last
```

### 5.2 The race condition

Two threads each add 1 to a shared `counter` ten million times. The result should be 20,000,000, but it is 19,345,221, then 19,221,041. [OSTEP Sec. 26.3-26.4]

```
counter = counter + 1    compiles to three instructions
mov 0x8049a1c, %eax      load counter into register eax
add $0x1, %eax           add 1 to eax
mov %eax, 0x8049a1c      store eax back to counter
```

```
PROBLEM 5.1   (lost update)                                     [OSTEP Fig. 26.7]
counter = 50 at the start. Show how two increments give 51.

Step  Thread 1              Thread 2      eax (running)   counter
1     load                                50              50
2     add                                 51              50
3     interrupt: save T1, restore T2
4                           load          50              50
5                           add           51              50
6                           store         51              51
7     interrupt: save T2, restore T1      51 (T1's)       51
8     store                               51              51

Answer   two increments ran, but counter went 50 → 51, not 52.
         T1 stored its stale register value over T2's result.
```

```
PROBLEM 5.2   (bank withdrawal)                                 [U2 s8]
Balance ₹1,000. Threads A and B each withdraw ₹700 at the same time.

→ A reads 1,000;  B reads 1,000
→ A computes 300; B computes 300
→ A writes 300;   B writes 300
Answer   ₹1,400 is paid out and ₹300 remains: a lost update.
         The correct result is one withdrawal and a refusal of the other.
```

### 5.3 Key terms, atomicity and requirements

| Term | Meaning [OSTEP Sec. 26.4; U2 s7-9] |
|---|---|
| **Critical section** | code that accesses a shared resource and **must not run in more than one thread at once** |
| **Race condition** (data race) | threads enter the critical section at about the same time, and the result depends on timing |
| **Indeterminate program** | contains races; output varies between runs |
| **Mutual exclusion** | if one thread is in the critical section, others are kept out |

**Atomic** means "as a unit": **all or nothing**. An interrupt finds an atomic instruction either not started or complete. One atomic instruction per operation is impossible (an "atomic B-tree update" instruction makes no sense). So the hardware gives **a few useful atomic instructions**, and with OS help we build general **synchronization primitives**. The same idea appears as **transactions** in databases and as journaling and copy-on-write in file systems (Sec. 4). [OSTEP Sec. 26.5]

```
Structure of code around a critical section                     [U2 s10]
entry section        request access (lock)
critical section     use the shared data
exit section         release access (unlock)
remainder section    other code

Requirements of a correct solution
→ Mutual exclusion:  at most one thread inside the critical section
→ Progress:          if the section is free, the choice of the next thread
                     cannot be postponed forever
→ Bounded waiting:   there is a limit on how many times others enter
                     before a waiting thread gets in
```

The OS was the **first concurrent program**: kernel structures (bitmaps, inodes, page tables, process lists) are critical sections, because an interrupt can come at any time. [OSTEP Sec. 26.7]

---

## 6. Locks

> **Key idea:** a lock makes a critical section behave as if it were one atomic instruction. Each design below fixes the weakness of the one before it.

```
Road map                                                        [OSTEP Ch 28]
disable interrupts         fails on multiple CPUs
→ flag with load/store     incorrect
→ test-and-set, CAS, LL/SC correct, but unfair and spinning
→ ticket lock              fair (FIFO), still spinning
→ yield                    less spinning, still starvation
→ queue + park/unpark      sleeps, fair
→ futex, two-phase lock    fast when uncontended, sleeps when needed
```

### 6.1 Basic idea and Pthread locks

A lock is a **variable** that is **available** (free) or **acquired** (held by exactly one thread, the **owner**). `lock()` returns only when the caller holds the lock; `unlock()` frees it, and a waiting thread can then acquire it. With locks, **at most one thread is active in the locked code**. [OSTEP Sec. 28.1; U2 s11-12]

POSIX calls a lock a **mutex** (mutual exclusion). [OSTEP Sec. 27.3, 28.2; U2 s14-17]

| Function | Purpose |
|---|---|
| `PTHREAD_MUTEX_INITIALIZER` or `pthread_mutex_init(&m, NULL)` | initialize (always) |
| `pthread_mutex_lock(&m)` | acquire; wait if held |
| `pthread_mutex_unlock(&m)` | release |
| `pthread_mutex_trylock(&m)` | acquire or fail at once with EBUSY |
| `pthread_mutex_timedlock(&m, &t)` | wait at most until time t |
| `pthread_mutex_destroy(&m)` | free the mutex |

```c
// Slide program [U2 s18]: two threads each add 1 to counter 5 times under one mutex
pthread_mutex_lock(&lock);
counter++;                       // critical section
printf("Thread %ld : Counter = %d\n", (long) arg, counter);
pthread_mutex_unlock(&lock);
// final counter = 10, every run
```

- **Check return codes** (use wrapper functions) and make **every access follow the same locking protocol**.
- One lock for everything is **coarse-grained**; one lock per data structure is **fine-grained** and allows more concurrency.

### 6.2 Building and evaluating a lock

Building a lock needs **hardware** (atomic instructions) and **OS** support. The **test** of the lock state and its **change** must be **one indivisible operation**. `volatile` does not make an operation atomic. [OSTEP Sec. 28.3; U2 s19-20]

| Criterion | Question [OSTEP Sec. 28.4; U2 s21] |
|---|---|
| **Correctness** | does it provide mutual exclusion? |
| **Fairness** | does every waiting thread get the lock eventually, or can one **starve**? |
| **Performance** | what is the overhead with no contention, with contention on **one CPU**, and with contention on **many CPUs**? |

Measures of lock performance [U2 s22]: **uncontended overhead**, **waiting time**, **throughput** (protected operations per unit time), **CPU consumption** (time spent spinning), **scalability** (behaviour as threads and cores increase).

### 6.3 Controlling interrupts

On a **single processor**: `lock()` = `DisableInterrupts()`, `unlock()` = `EnableInterrupts()`. Nothing can interrupt the critical section, so it runs as a unit. [OSTEP Sec. 28.5; U2 s23-24]

| Advantage | Problems |
|---|---|
| simple | every thread must be **trusted** with a privileged operation (a greedy or buggy program can take the CPU forever or hang the system) |
| | **fails on multiprocessors**: other CPUs still run |
| | interrupts can be **lost** if disabled too long (a missed disk completion) |
| | long disabled periods hurt responsiveness |

It is used only **inside the OS**, which trusts itself, for short sections.

### 6.4 A failed attempt: a flag with loads and stores

```c
void lock(lock_t *m)   { while (m->flag == 1) ; m->flag = 1; }   // TEST, then SET
void unlock(lock_t *m) { m->flag = 0; }
```

```
PROBLEM 6.1   (why the flag lock fails)                         [OSTEP Sec. 28.6]
→ T1 tests: flag = 0;  interrupt before T1 sets it
→ T2 tests: flag = 0;  T2 sets flag = 1 and enters
→ T1 resumes and sets flag = 1, and also enters
Answer   BOTH threads are in the critical section: no mutual exclusion.
         The test and the set are two separate steps.
```

- Waiting by checking the flag in a loop is **spin-waiting**. On one CPU it wastes a whole time slice, because the owner cannot run while the waiter spins.
- To test a lock design, **think like a malicious scheduler** that interrupts at the worst moment.
- Dekker's and Peterson's algorithms use only loads and stores (`flag[2]` and `turn`), but they fail on modern hardware with **relaxed memory consistency**. [OSTEP Sec. 28.7]

### 6.5 Test-and-set spin lock

**Test-and-set** (atomic exchange; x86 `xchg`, SPARC `ldstub`) **returns the old value and stores a new value, as one atomic step**. [OSTEP Sec. 28.7; U2 s25-27]

```c
int TestAndSet(int *old_ptr, int new) {   // done atomically by the hardware
    int old = *old_ptr;
    *old_ptr = new;
    return old;
}
void lock(lock_t *l)   { while (TestAndSet(&l->flag, 1) == 1) ; }   // spin
void unlock(lock_t *l) { l->flag = 0; }
```

```
PROBLEM 6.2   (two threads, one test-and-set)                   [U2 s26]
flag = 0. T1 and T2 run TestAndSet at the same time.

→ the hardware SERIALIZES the two instructions on the same location
→ T1: returns 0, sets flag = 1 → T1 holds the lock
→ T2: returns 1 (flag already 1) → T2 spins until T1 stores 0
Answer   only one thread can receive the old value 0
```

- On one CPU, a spin lock needs a **preemptive scheduler** (a timer interrupt); otherwise the spinner never gives up the CPU.
- C11 version [U2 s29]: `atomic_flag_test_and_set_explicit(&f, memory_order_acquire)` and `atomic_flag_clear_explicit(&f, memory_order_release)`. Acquire/release ordering makes the writes inside the critical section visible to the next owner.

**Evaluating spin locks** [OSTEP Sec. 28.8; U2 s28, s30-32]:

| Criterion | Result |
|---|---|
| Correctness | **yes** |
| Fairness | **no**: no FIFO order, a thread can **starve** |
| Performance, one CPU | poor: if the owner is preempted, each of the other **N − 1** threads may spin a whole time slice |
| Performance, many CPUs | reasonable when threads ≈ CPUs and critical sections are short |

Many spinners on one variable also cause **cache-coherence traffic**. A spin lock suits **very short** waits; a **blocking mutex** suits long waits, but pays the cost of a wake-up and a context switch.

### 6.6 Compare-and-swap and LL/SC

**Compare-and-swap (CAS)** (SPARC; compare-and-exchange on x86) writes `new` **only if** the current value equals `expected`, and always returns the original value. [OSTEP Sec. 28.9; U2 s33-39]

```c
int CompareAndSwap(int *ptr, int expected, int new) {   // atomic
    int original = *ptr;
    if (original == expected) *ptr = new;
    return original;
}
void lock(lock_t *l) { while (CompareAndSwap(&l->flag, 0, 1) == 1) ; }
```

```
PROBLEM 6.3   (CAS outcomes)                                    [U2 s34]
→ current 10, expected 10, new 20:  values match → memory becomes 20; returns 10
→ current 15, expected 10, new 20:  no match → memory stays 15; CAS fails
```

- As a spin lock, CAS behaves like test-and-set.
- CAS is **more powerful**: it detects that a value has changed, so it supports **lock-free** algorithms. These must handle the **ABA problem**: a value changes A → B → A, and CAS does not notice.
- In C11, `atomic_compare_exchange_strong_explicit` writes the current value into `expected` on failure, so reset `expected` before you retry.

**Load-linked / store-conditional (LL/SC)** (MIPS, Alpha, PowerPC, ARM) is a pair of instructions. [OSTEP Sec. 28.10; U2 s40-44]
- **LL** loads a value and sets a **reservation** on the address.
- **SC** stores **only if no store to that address happened since the LL**. It returns 1 on success and 0 on failure.

```c
void lock(lock_t *l) {
    while (1) {
        while (LoadLinked(&l->flag) == 1) ;          // spin until it looks free
        if (StoreConditional(&l->flag, 1) == 1) return;   // got it
        // else: someone else stored first; try again
    }
}
// short form:  while (LoadLinked(&flag) || !StoreConditional(&flag, 1)) ;
```

```
PROBLEM 6.4   (LL/SC counter increment)                         [U2 s41-42]
counter = 10.

No interference
→ T1: LL reads 10 (reservation set);  computes 11;  SC succeeds → counter = 11

With interference
→ T1: LL reads 10
→ T2: writes 15 to counter → T1's reservation is cancelled
→ T1: SC fails (returns 0)
→ T1: retries: LL reads 15, computes 16, SC succeeds → counter = 16
Answer   the retry stops T1 from overwriting T2's newer value
```

### 6.7 Fetch-and-add and the ticket lock

**Fetch-and-add** atomically adds 1 to a value and returns the **old** value. [OSTEP Sec. 28.11; U2 s45-49]

```c
int FetchAndAdd(int *ptr) { int old = *ptr; *ptr = old + 1; return old; }   // atomic

typedef struct { int ticket; int turn; } lock_t;     // both start at 0
void lock(lock_t *l)   { int myturn = FetchAndAdd(&l->ticket);
                         while (l->turn != myturn) ; }    // spin until my turn
void unlock(lock_t *l) { l->turn = l->turn + 1; }
```

The **ticket lock** (Mellor-Crummey and Scott) gives **FIFO order**: every thread that takes a ticket **will** enter after the threads ahead of it. This is the progress guarantee that test-and-set lacks. Waiters still **spin**. [OSTEP Sec. 28.11; U2 s52]

```
PROBLEM 6.5   (ticket lock trace)                               [U2 s46, s53]
ticket = turn = 0. T1, T2, T3 call lock() in that order.

→ T1 gets ticket 0, T2 gets 1, T3 gets 2;  ticket is now 3
→ turn = 0 → T1 enters;  T2 and T3 spin
→ T1 unlocks → turn = 1 → T2 enters
→ T2 unlocks → turn = 2 → T3 enters
→ T3 unlocks → turn = 3 = ticket → lock free
Slide form   now_serving = 5; tickets 5, 6, 7 enter in that order
Also         a counter at 100 with four fetch-and-adds returns 100, 101, 102,
             103 (one each, in some order) and ends at 104
```

| | CAS | LL/SC | Fetch-and-add |
|---|---|---|---|
| action | compare; replace if equal | load with reservation; conditional store | add; return old value |
| condition | current == expected | no store since LL | none |
| result | original value | SC success (1) / failure (0) | old value |
| typical use | locks, lock-free code | locks, lock-free code | counters, ticket lock |

[U2 s50]

### 6.8 Too much spinning, and yield

Hardware locks are correct but waste CPU: if the owner is preempted, the waiters spin uselessly. **Hardware support alone cannot fix this; the OS must help.** [OSTEP Sec. 28.12]

```
PROBLEM 6.6   (cost of spinning)                                [OSTEP Sec. 28.12]
100 threads on one CPU, round-robin, 10 ms time slice. The owner is
preempted while holding the lock.
→ each of the 99 waiters runs a full slice, spinning
Answer   99 × 10 ms = 990 ms of wasted CPU before the owner runs again
```

First idea: `while (TestAndSet(&flag, 1) == 1) yield();`. `yield()` moves the caller from **running to ready**, so the owner can run. With two threads this works well. With 100 threads, every waiter still runs and yields, paying a **context switch** each time, and **starvation** is still possible. [OSTEP Sec. 28.13]

### 6.9 Using queues: sleeping instead of spinning

The lock must decide **who gets it next**. It needs a **queue** and OS calls that put a thread to sleep. Solaris provides `park()` (put the caller to sleep) and `unpark(threadID)` (wake that thread). [OSTEP Sec. 28.14; U2 s51, s55]

```c
typedef struct { int flag; int guard; queue_t *q; } lock_t;

void lock(lock_t *m) {
    while (TestAndSet(&m->guard, 1) == 1) ;   // spin briefly on guard
    if (m->flag == 0) {                       // lock free: take it
        m->flag = 1;  m->guard = 0;
    } else {                                  // lock held: queue up and sleep
        queue_add(m->q, gettid());
        m->guard = 0;                         // release guard BEFORE park()
        park();
    }
}
void unlock(lock_t *m) {
    while (TestAndSet(&m->guard, 1) == 1) ;
    if (queue_empty(m->q)) m->flag = 0;       // nobody waiting: free the lock
    else unpark(queue_remove(m->q));          // hand the lock directly to the next
    m->guard = 0;                             // (flag stays 1)
}
```

[OSTEP Sec. 28.14, Fig. 28.9]

- `flag` is the real lock. `guard` is a small spin lock that protects `flag` and the queue, so spinning is limited to a few instructions.
- A waiter **releases the guard before park()**; otherwise nobody could ever unlock.
- On unlock, the next waiter is woken and the lock is **handed directly** to it (flag stays 1). The queue order prevents starvation.

| Ticket lock | Blocking queue |
|---|---|
| waiters take tickets and poll the serving counter | waiters are placed in a queue and sleep |
| FIFO order is simple | unlock selects and wakes a waiter |
| waiting uses CPU (spinning) | the CPU is free for other work |

[U2 s54]

> **Trap: wakeup/waiting race (lost-wakeup problem).** A thread releases the guard but is interrupted before `park()`. The owner unlocks and calls `unpark()` for it. The thread then calls `park()` and may **sleep forever**. Fix: Solaris **`setpark()`**, called before releasing the guard: a later `park()` returns at once if an `unpark()` already happened. Another fix passes the guard into the kernel. [OSTEP Sec. 28.14; U2 s56]

**Priority inversion:** low-priority T1 holds a spin lock; high-priority T2 preempts it and spins forever, so the system hangs. With three threads it happens even without spin locks: T3 (high) waits for T1 (low), while T2 (middle) runs instead of T1. Fixes: avoid spin locks, **priority inheritance** (temporarily raise the holder's priority), or give all threads the same priority. [OSTEP Sec. 28.14, aside]

### 6.10 Different OS, different support

All three systems follow one strategy: **an atomic fast path in user space when there is no contention, and kernel-assisted sleeping when there is contention**. [OSTEP Sec. 28.15; U2 s57-61]

| OS | Mechanism | Main idea |
|---|---|---|
| **Linux** | **futex** | each futex has a memory address and an **in-kernel queue**; `futex_wait(addr, expected)` sleeps **only if** `*addr == expected` (this closes the wakeup race); `futex_wake(addr)` wakes one waiter |
| **Solaris** | **park / unpark / setpark** | suspend and wake threads; the queue is in the lock library |
| **Windows** | **CRITICAL_SECTION** | mutual exclusion among threads of one process; may spin briefly, then waits efficiently |

```
glibc (NPTL) futex mutex: ONE 32-bit integer                    [OSTEP Sec. 28.15, Fig. 28.10]
bit 31        = lock held  (so a negative value means "held")
other bits    = number of waiters
uncontended lock    one atomic bit test-and-set on bit 31
uncontended unlock  one atomic add of 0x80000000: clears bit 31;
                    result 0 → no waiters, done
                    result ≠ 0 → waiters exist → futex_wake()
```

```
PROBLEM 6.7   (futex word)                                      [OSTEP Sec. 28.15]
The lock is held and 2 threads wait.
→ word = bit 31 set + 2 in the low bits
→ unlock adds 0x80000000 → bit 31 clears → word = 2 ≠ 0
Answer   unlock calls futex_wake() and one waiter is woken
```

### 6.11 Two-phase locks

Spinning helps **if the lock is about to be released**. A **two-phase lock** first **spins for a while** (phase 1). If it still lacks the lock, it **sleeps** until the lock is free (phase 2). The idea dates to **Dahm locks** (early 1960s). [OSTEP Sec. 28.16; U2 s62-63]

```
Two-phase lock (slide pseudocode)                               [U2 s64]
lock():
    for attempt = 1 to SPIN_LIMIT:
        if try_acquire_lock(): return       ← phase 1: spin (cheap for short waits)
        cpu_relax()
    enqueue_current_thread()
    while not try_acquire_lock():
        park_current_thread()               ← phase 2: sleep (frees the CPU)
    remove_from_wait_queue()
unlock():
    release_lock()
    if wait_queue_is_not_empty(): wake_one_waiter()
```

- The Linux futex lock is a two-phase lock that **spins once**. A generalization spins for a fixed time, then uses the futex to sleep.
- Short critical sections are served by the cheap spin; long ones by sleeping. It is a **hybrid**; whether it wins depends on the hardware, the number of threads and the workload.

**Adaptive mutex** [U2 s65]: it decides at run time. It **spins** if the owner is **running on another CPU** (likely to finish soon), and **blocks** if the owner is **not running** or the wait grows. "Adaptive" does not mean optimal.

In summary, real locks combine **a powerful hardware instruction** with **OS support** (park/unpark, futex). [OSTEP Sec. 28.17]

| Lock | Correct | Fair | Waiting |
|---|---|---|---|
| disable interrupts | 1 CPU only | - | none |
| load/store flag | **no** | no | spin |
| TAS / CAS / LL-SC | yes | no | spin |
| ticket lock | yes | **yes (FIFO)** | spin |
| TAS + yield | yes | no | yield |
| queue + park/unpark | yes | yes | sleep |
| futex / two-phase | yes | depends on implementation | spin, then sleep |

```
SCENARIO 6.1   (choose the lock)                                [OSTEP Ch 28]
(a) A kernel updates a 3-instruction counter shared by 16 CPU cores.
(b) A web server thread waits for a database row lock that may be held for
    hundreds of milliseconds.
(c) Threads complain that one of them never gets the lock under heavy load.
(d) A single-CPU embedded device with a short critical section inside its OS.

(a) very short section, many CPUs → SPIN LOCK (test-and-set or CAS)
(b) long wait → sleep instead of spin → MUTEX built on a futex / two-phase lock
(c) starvation → a FAIR lock: TICKET LOCK (fetch-and-add, FIFO) or a queue lock
(d) one CPU, trusted kernel code → DISABLE INTERRUPTS around the section
```

---

# CIE Practice Paper

**Max marks 50 · Answer all questions.**

| Q | Question | Marks | See |
|---|---|---|---|
| 1a | Explain the three roles of an OS. Differentiate a system call from a procedure call. | 5 | Sec. 1.1-1.2 |
| 1b | Two copies of mem.c print the same address but update separate values. Explain. Why is there no private virtual disk? | 5 | Sec. 1.3 |
| 2a | Draw the process state diagram. Trace P0 (3 ticks, 3-tick I/O, 2 ticks) and P1 (5 ticks), with and without switching on I/O. | 6 | Sec. 2.4 |
| 2b | How many lines and children: `for (i = 0; i < 4; i++) fork(); printf("hi\n");`? | 4 | Sec. 3.6 |
| 3a | Explain data journaling with its recovery. Why must TxE be written last? | 6 | Sec. 4.5 |
| 3b | With T(pos) = 10 ms and R(peak) = 100 MB/s, how much must LFS buffer for 90% and 95% of the peak rate? | 4 | Sec. 4.6 |
| 4a | Show with the assembly trace how an update is lost. Define race condition and critical section. | 5 | Sec. 5.2-5.3 |
| 4b | State the three requirements of a critical-section solution. | 5 | Sec. 5.3 |
| 5a | Explain test-and-set and the ticket lock with code. Trace three threads through the ticket lock. | 6 | Sec. 6.5, 6.7 |
| 5b | Explain the park/unpark queue lock and the wakeup race. | 4 | Sec. 6.9 |

```
Answer key (short)
2a   with switching 10 ticks (100%);  without 13 ticks (76.9%)
2b   2⁴ = 16 lines, 15 children
3b   9 MB;  19 MB
5a   tickets 0, 1, 2 enter in order; turn ends at 3
```

---

# Revision Appendix

## A. Formula and number sheet

```
Context-switch overhead    switch time / time slice            6 µs / 10 ms = 0.06%
Inode address              start + i-number × inode size
Inode sector               (block × block size + start) / sector size
Max file size              (direct + P + P² + P³) × block size, P = block size / pointer size
I/O costs (vsfs)           open path: 1 read per inode + 1 per directory data block
                           read: 3 per block;  create: 10;  allocating write: 5 per block
Disk I/O time              T(I/O) = T(seek) + T(rotation) + T(transfer)
LFS buffer                 D = F / (1 − F) × R(peak) × T(pos)
Journal writes / append    none 3, data 8, ordered 7
Spin waste (1 CPU)         (N − 1) × time slice
fork count                 n forks → 2ⁿ processes, 2ⁿ − 1 children
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| Virtualization | turn a physical resource into an easier virtual form |
| System call | jump into the OS that also raises privilege |
| Trap table | handler addresses, installed by the OS at boot |
| Limited direct execution | run the program on the CPU, with hardware limits |
| Process / PCB | running program / its kernel record |
| Zombie | exited process waiting for its parent's wait() |
| fork / exec / wait | copy / replace / block until a child exits |
| File descriptor | per-process integer capability for an open file |
| Inode | per-file metadata and block pointers |
| Hard link / symlink | another name for an inode / a file holding a path |
| Journaling | log the update first, then write in place |
| Checkpoint | write journaled blocks to their final places |
| LFS / imap / CR | log-only file system / inode map / checkpoint region |
| Race condition | result depends on thread timing |
| Critical section | code that only one thread may run at a time |
| Mutex | POSIX lock |
| Spin lock | waits in a loop |
| CAS / LL-SC / FAA | atomic compare-swap / reservation pair / fetch-and-add |
| Ticket lock | FIFO lock from fetch-and-add |
| park / unpark | sleep / wake a thread (Solaris) |
| Futex | Linux user-space fast path + kernel wait queue |
| Two-phase lock | spin, then sleep |

## C. Figure index

| Fig. | File | Topic | OSTEP |
|---|---|---|---|
| 1.1 | `img/aos_fig6_2.png` | LDE protocol | Fig. 6.2 |
| 2.1 | `img/aos_fig4_1.png` | loading a program | Fig. 4.1 |
| 2.2 | `img/aos_fig4_2.png` | process states | Fig. 4.2 |
| 2.3 | `img/aos_fig6_3.png` | LDE with timer interrupt | Fig. 6.3 |
| 3.1 | `img/aos_fig39_3.png` | shared open file table | Fig. 39.3 |
| 4.1 | `img/aos_fig39_1.png` | directory tree | Fig. 39.1 |
| 4.2 | `img/aos_vsfs.png` | vsfs layout | Sec. 40.2 |
| 4.3 | `img/aos_ext3.png` | ext3 layout | Sec. 42.3 |
| 4.4 | `img/aos_txdata.png` | data journal transaction | Sec. 42.3 |
| 4.5 | `img/aos_journal_circ.png` | circular journal | Sec. 42.3 |
| 4.6 | `img/aos_fig42_2.png` | metadata journaling timeline | Fig. 42.2 |
| 4.7 | `img/aos_lfs_segment.png` | LFS segment | Ch 43 |
| 4.8 | `img/aos_lfs_cr.png` | CR → imap → inode | Sec. 43.6 |
| 5.1 | `img/aos_fig26_1.png` | thread address spaces | Fig. 26.1 |
