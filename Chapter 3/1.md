# Operating System Concepts — My Notes

*Operating System Concepts (Silberschatz)*

---

## Chapter 1: Batch System vs Time-Shared System

### Batch System

- Used by early computers (1950s–60s).
- Users submitted **jobs** (program + data, often on punched cards) to an operator.
- Similar jobs were grouped into a **batch** and run **one after another**.
- **No user interaction** while a job ran. Output was collected hours or days later.
- **Main goal:** keep the expensive CPU busy.
- **Problem:** the CPU sat idle while waiting on slow I/O.

**Analogy:** dropping clothes at a laundry shop. You hand them over and pick them up later.
**Modern example:** a background job queue (Celery, BullMQ) or a nightly cron job.

### Time-Shared System

- Came after batch systems (1960s onward).
- **Many users** share one computer at the same time through terminals.
- The CPU switches rapidly between programs, giving each a small **time slice**.
- Switching is so fast that each user feels they have the whole computer.
- **Interactive:** you type a command and get a quick response.
- **Main goal:** fast response time for users.

**Analogy:** a chess master playing 20 boards at once, one move at each in turn.
**Modern example:** many users SSH'd into a Linux server, or a laptop running VS Code, Chrome and Docker together.

### Quick Comparison

| | Batch System | Time-Shared System |
|---|---|---|
| User interaction | None while running | Interactive |
| Execution | One job after another | Rapid switching between programs |
| Response time | Hours or days | About a second |
| Main goal | Keep the CPU busy | Fast response for users |

### Key Takeaway

- "Job" comes from the batch era; "task" or "user program" from the time-sharing era.
- The book later calls all of these **processes**, and uses "job" and "process" interchangeably.

---

## Chapter 3: Process Concept

### What is a Process?

- **A process is a program in execution.**
- **Program** = passive. Just a file sitting on disk (e.g. `node`, `python`, an `.exe`).
- **Process** = active. That program loaded into memory and running.
- One program can create many processes. Opening 3 terminal windows = 3 processes from the same program.

**Analogy:** a program is a recipe written in a book; a process is someone actually cooking from it.

### Memory Layout of a Process (Figure 3.1)

```
 max address  ┌─────────────┐
              │    stack    │  ↓ grows downward
              │             │
              │  (free gap) │
              │             │
              │    heap     │  ↑ grows upward
              ├─────────────┤
              │    data     │  fixed size
              ├─────────────┤
              │    text     │  fixed size
   0 address  └─────────────┘
```

| Section | What it holds | Size |
|---|---|---|
| **Text** | The executable code (machine instructions) | Fixed |
| **Data** | Global (and static) variables | Fixed |
| **Heap** | Memory allocated dynamically while the program runs | Grows / shrinks |
| **Stack** | Temporary data for function calls: parameters, return addresses, local variables | Grows / shrinks |

### Each Section with an Example

```c
#include <stdlib.h>

int count = 0;                 // DATA  — global variable

int add(int a, int b) {        // a, b → STACK (function parameters)
    int result = a + b;        // result → STACK (local variable)
    return result;
}

int main() {                   // the compiled code of main/add → TEXT
    int x = 5;                 // STACK — local variable
    int *arr = malloc(100 * sizeof(int));  // HEAP — dynamic allocation
    add(x, 10);                // a new stack frame is pushed, then popped on return
    free(arr);                 // heap memory released
    return 0;
}
```

### Stack vs Heap (the important part)

- **Stack** — automatic. Each function call pushes a "frame"; when the function returns, the frame is popped. Fast and cleaned up for you.
- **Heap** — manual or managed. Memory stays until it's freed (`free()` in C) or garbage-collected (JS, Python, Java).
- Stack and heap **grow toward each other** into the free gap. The OS must make sure they don't overlap.

### Real-World Errors That Map to This

- **Stack overflow** → infinite recursion keeps pushing frames until the stack runs out.
- **Memory leak** → heap memory allocated but never freed, so the process keeps growing.
- **"JavaScript heap out of memory"** (Node.js) → the V8 heap hit its limit.

### Key Takeaway

- Process = program + everything needed to run it (memory sections, CPU state, open files, etc.).
- Text and data are **fixed**; heap and stack **change size** while the program runs.

---

## Chapter 3: Process Scheduling

### Multiprogramming vs Time Sharing (the goals)

| | Multiprogramming | Time Sharing |
|---|---|---|
| Goal | Keep **some process running at all times** | Switch the CPU between processes **so often that users can interact** with each one |
| Focus | Maximize **CPU utilization** (never let the CPU sit idle) | Fast **response time** for users |
| In short | "Don't waste the CPU" | "Make every program feel responsive" |

- Time sharing builds on multiprogramming: keep many processes in memory, **and** switch between them very quickly.
- Both goals need something to decide **which process runs next** → that's the **process scheduler**.

### What is the Process Scheduler?

- The part of the OS that **picks one process from the available (ready) processes** and gives it a CPU core to run on.
- **One core can run only one process at a time.**
  - **Single-core CPU** → only 1 process actually running at any moment.
  - **Multicore CPU** → up to N processes running at once (N = number of cores).
- If there are **more processes than cores**, the extra ones **wait** until a core is free.

**Analogy:** a restaurant kitchen.
- **Cooks** = CPU cores (each cooks one order at a time)
- **Orders** = processes
- **Head chef deciding which order is cooked next** = process scheduler
- 4 cooks, 20 orders → 4 are being cooked, 16 wait in line.

### Queues the Scheduler Uses

- **Ready queue** — processes in memory that are ready to run and just **waiting for a CPU core**.
- **Wait queue** — processes waiting for some **event**, like disk I/O, network data or user input. They can't use the CPU yet anyway.
- When the event finishes (e.g. the file is read), the process moves back to the **ready queue**.

```
   new process
        │
        ▼
  ┌──────────────┐   scheduler picks   ┌─────────┐
  │ Ready queue  │ ──────────────────▶ │   CPU   │ ──▶ finished
  └──────────────┘                     └─────────┘
        ▲                                   │
        │   I/O done                        │ needs I/O / time slice over
        │                                   ▼
  ┌──────────────┐                   (back to ready queue
  │  Wait queue  │ ◀──── waits for I/O    or into wait queue)
  └──────────────┘
```

### Degree of Multiprogramming

- = **the number of processes currently in memory**.
- More processes in memory → higher chance there's always something ready to run → better CPU utilization (up to a point).

### Context Switch (quick intro)

- When the CPU switches from one process to another, the OS **saves the state** of the current process (registers, program counter, etc.) and **loads the state** of the next one.
- This is called a **context switch**.
- It is **pure overhead**: no useful work happens during the switch, so it has to be fast.

### Real-World Connection

- **`nproc`** on Linux → shows how many cores you have (= max processes truly running at once).
- **Load average in `top` / `uptime`** → roughly how many processes are running or waiting for a core.
  - Load average 8 on a 4-core machine → about 4 running and 4 waiting in the ready queue.
- **Kubernetes scheduler** works on the same idea at a bigger scale: it picks which **node** a pod runs on, like the OS picks which **core** a process runs on.

### Key Takeaway

- **Multiprogramming** = keep the CPU busy. **Time sharing** = keep users happy with quick responses.
- The **process scheduler** chooses which ready process runs on each core.
- One core = one running process at a time; extra processes wait in the **ready queue**.

---

## Chapter 3: Operations on Processes — Process Creation

### 1. Process Tree and PID

- A process can create new processes. The creator is the **parent**; the new ones are its **children**.
- Children can create their own children → this forms a **tree of processes**.
- Each process has a unique number: the **PID (process identifier)**. The kernel uses it to look up that process's details.
- On Linux, **`systemd` (PID 1)** is the first user process started at boot and the root parent of all user processes.
- `systemd` starts service processes, e.g.:
  - **`logind`** — manages users who log in directly (user logs in → gets a `bash` shell → runs `ps`, `vim` from it)
  - **`sshd`** — manages users connecting over SSH
- Linux often says **"task"** instead of "process".

```
systemd (pid 1)
├── logind
│   └── bash (pid 8416)
│       ├── ps
│       └── vim
└── sshd
    └── ...
```

### 2. Seeing Processes

- `ps -el` → list all active processes with full details
- `pstree` → show them as a tree

### 3. Resources for a Child Process

- A child needs resources: **CPU time, memory, files, I/O devices**.
- It can get them:
  - **directly from the OS**, or
  - **from a share of the parent's resources** (parent splits them among children, or lets them share memory/files).
- Limiting a child to the parent's resources prevents one process from **overloading the system** by creating too many children.
- The parent can also pass **starting input** to the child (e.g. the filename `hw1.c` for a child that displays a file).

### 4. Two Ways the Parent Can Run

1. The parent **keeps running at the same time** as its children.
2. The parent **waits** until some or all of its children finish.

### 5. Two Possibilities for the Child's Memory

1. The child is a **copy of the parent** (same program and data).
2. The child **loads a new program** into its memory.

### 6. UNIX/Linux: `fork()`, `exec()`, `wait()`

- **`fork()`** — creates a new process that is a **copy of the parent's memory**.
  - Both parent and child continue from the **same line right after `fork()`**.
  - Only difference is the return value:
    - **child** → `fork()` returns **0**
    - **parent** → returns the **child's PID** (> 0)
    - **< 0** → fork failed
- **`exec()`** — replaces the process's memory with a **new program**.
  - **Does not return** if it succeeds (the old program is gone). Only returns on error.
- **`wait()`** — parent **pauses** (leaves the ready queue) until a child finishes.
- The child inherits the parent's privileges, scheduling settings, and **open files**.

### 7. The C Example (Figure 3.8)

```c
pid = fork();                        // now there are 2 processes

if (pid < 0) {                       // error
    fprintf(stderr, "Fork Failed");
} else if (pid == 0) {               // CHILD
    execlp("/bin/ls", "ls", NULL);   // becomes the `ls` program
} else {                             // PARENT
    wait(NULL);                      // wait for child to finish
    printf("Child Complete");
}
```

- If the child skipped `exec()`, both would run the **same code**, each with its **own copy of the data**.

### 8. Windows: `CreateProcess()`

- Similar to `fork()` (parent creates a child), but:
  - The child **does not copy the parent's memory** — you must say **which program to load** at creation.
  - `fork()` takes **no parameters**; `CreateProcess()` takes **at least 10**.
- Book example launches `mspaint.exe`.
- Uses two structures:
  - **`STARTUPINFO`** — settings for the new process (window size, input/output handles)
  - **`PROCESS_INFORMATION`** — the new process's handle and IDs
- **`WaitForSingleObject()`** = Windows version of `wait()`.

### Quick Comparison

| | UNIX / Linux | Windows |
|---|---|---|
| Create a child | `fork()` | `CreateProcess()` |
| Child's memory | Copy of the parent | New program loaded right away |
| Load a new program | `exec()` (separate step) | Part of `CreateProcess()` |
| Parent waits | `wait()` | `WaitForSingleObject()` |
| Parameters | None | 10 or more |

### Real-World Connection

- **Your terminal:** typing `ls` in bash → bash `fork()`s a child → child `exec()`s `ls` → bash `wait()`s. Exactly Figure 3.8.
- **PostgreSQL** forks a new process for every client connection.
- **Node.js** `child_process.spawn()` uses the same fork + exec idea underneath.
- **Docker:** the main process in a container gets **PID 1**, playing the role `systemd` plays on a normal Linux system.

### Key Takeaway

- Processes form a **tree**; each has a unique **PID**; `systemd` (PID 1) is the root on Linux.
- UNIX creates processes in two steps: **`fork()`** (copy) + **`exec()`** (load new program).
- Windows does it in one step with **`CreateProcess()`**.
