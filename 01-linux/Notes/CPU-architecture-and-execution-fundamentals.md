# CPU Architecture and Execution Fundamentals

Date: 25 November and 1 December 2026  
Related lesson: LAB-001 — Operating System Fundamentals (supplement)  
Status: Initial learning complete; independent retention of new topics pending

## Learning objectives

- Distinguish a CPU, core, socket, logical CPU, program, process and software thread.
- Explain concurrency, parallelism, scheduling, context switching and SMT.
- Interpret CPU frequency, cache hierarchy, ISA, virtualisation, NUMA and vulnerability reports.
- Recognise why higher specification numbers do not necessarily imply better application performance.

## What is it?

The CPU (Central Processing Unit) executes machine instructions. A physical processor can contain multiple cores. Each core has processing resources, and a hardware thread is a hardware execution context that the operating system can schedule work onto. Linux typically represents each exposed hardware execution context as a logical CPU (in a VM, these are virtual CPUs).

| Term | Meaning |
|---|---|
| Socket | Processor package location/interface; Linux reports topology, which may be virtual. Some CPUs are soldered rather than installed in removable sockets. |
| Core | Physical processing unit within a processor. |
| Hardware thread | Hardware execution context, including architectural state; may share resources with another context on the same core. |
| Logical CPU | Schedulable CPU visible to the OS. |
| Program | Stored instructions and associated data; it need not be executing. |
| Process | An executing instance of a program, with an identity, address space and resources. A process can be waiting rather than executing at a given instant. |
| Software thread | A schedulable sequence of execution within a process, with its own execution state and stack. Threads in a typical process share its address space and resources. |

One program can be launched as several processes. A process can contain multiple threads; the OS can schedule those threads independently. This is a simplified model: a real application can use multiple programs or processes, and a process can replace its program image during its lifetime.

```mermaid
flowchart TD
    P[Program on storage] --> A[Process A]
    P --> B[Process B]
    A --> T1[Software thread 1]
    A --> T2[Software thread 2]
    B --> T3[Software thread 3]
    T1 --> S[OS scheduler]
    T2 --> S
    T3 --> S
    S --> H1[Logical CPU 0]
    S --> H2[Logical CPU 1]
```

## Why does it exist?

A general-purpose OS manages shared hardware to allow applications to run efficiently and safely. Scheduling allocates CPU time, while memory management allocates memory and enforces access restrictions. An OS is not required for every CPU instruction: firmware and purpose-built bare-metal programs can execute without a general-purpose OS.

The processor is a kitchen; cores are chefs; a program is a recipe; a process is an active instance of meal preparation; software threads are sequences of work. The scheduler assigns work to execution contexts. Adding recipes or work does not create more chefs.

## How does it work?

### 1. CPU scheduling and context switching

Concurrency means tasks make progress over overlapping periods; parallelism means execution at the same time. Concurrency can occur on single-core and multicore systems. A scheduler decides which runnable threads receive CPU time. A context switch saves one thread's execution state and restores another's, allowing interrupted work to resume. Round-robin is one possible scheduling algorithm, not a description of all Linux scheduling.

Illustrative scheduling with four cores and one hardware thread per core:

| Execution context | Time slice 1 | Time slice 2 | Time slice 3 |
|---|---|---|---|
| Core 1 | T1 | T5 | T1 |
| Core 2 | T2 | T6 | T2 |
| Core 3 | T3 | T7 | T3 |
| Core 4 | T4 | T8 | T4 |

This is a conceptual timeline, not a captured scheduler trace. At most four software threads occupy those four contexts at an instant. Eight can progress over time. They do not need to finish together. Real scheduling also depends on runnable state, priorities, affinity and competing work.

Independent tasks can benefit from additional cores; an indivisible single-threaded CPU-bound task cannot automatically use all cores. More cores increase potential throughput rather than guaranteeing lower latency for each task.

### 2. CPU topology and simultaneous multithreading (SMT)

For a uniform topology with all contexts exposed and online:

```text
Total cores = sockets × cores per socket
Logical CPUs = sockets × cores per socket × hardware threads per core
```

The Debian WSL 2 lab reported one socket, four cores per socket, two threads per core and eight logical CPUs. SMT (Intel Hyper-Threading on supported processors) allows two hardware contexts within a physical core to make progress simultaneously, sharing some execution resources. It is not equivalent to two independent physical cores.

```mermaid
flowchart TD
    S[One reported socket] --> C0[Core 0]
    S --> C1[Core 1]
    S --> C2[Core 2]
    S --> C3[Core 3]
    C0 --> A[Two hardware contexts]
    C1 --> B[Two hardware contexts]
    C2 --> C[Two hardware contexts]
    C3 --> D[Two hardware contexts]
```

The diagram is schematic; it does not assign actual Linux logical CPU numbers to cores. See the practical lab for the observed guest topology.

| Configuration | Physical cores | Threads per core | Logical CPUs |
|---|---:|---:|---:|
| SMT enabled (illustrative) | 4 | 2 | 8 |
| SMT disabled (illustrative) | 4 | 1 | 4 |
| Eight independent cores, no SMT | 8 | 1 | 8 |

Disabling SMT does not remove physical cores or necessarily halve performance. Two processors exposing eight logical CPUs need not have identical throughput. Actual results depend on workload, resource contention and other architectural differences. No firmware setting was changed during the session.

### 3. Clock frequency

Frequency measures clock cycles per second. A hertz (Hz) is one cycle per second; a megahertz is one million; a gigahertz is one billion. The CPU model string in the lab includes 1.90 GHz, corresponding to 1.9 billion cycles per second at that frequency, not necessarily its live operating frequency.

Clock cycles are not the same as completed instructions. The number of instructions completed per cycle depends on the processor and workload. Some operations take several cycles; modern processors may complete multiple instructions per cycle. Frequency, architecture, memory latency, thermal limits and workload all influence performance.

### 4. CPU cache and memory hierarchy

Cache is small, fast memory that keeps instructions and data near the CPU execution resources. It reduces the time spent accessing slower memory. Capacity (bytes) is distinct from latency (time). Cache is faster because of its design, memory technology and placement, not merely because its capacity is smaller.

The following topology is the one reported by our WSL 2 guest:

| Level | Reported total | Instances | Capacity per instance |
|---|---:|---:|---:|
| L1d (data) | 128 KiB | 4 | 32 KiB |
| L1i (instructions) | 128 KiB | 4 | 32 KiB |
| L2 | 1 MiB | 4 | 256 KiB |
| L3 | 8 MiB | 1 | 8 MiB |

The reported pattern is consistent with per-core L1 and L2 and a shared L3. Detailed sharing and topology can be inspected separately. Cache organisation varies by CPU.

```mermaid
flowchart TD
    Q[CPU data request] --> L1[L1 data cache]
    L1 -->|Miss| L2[L2 cache]
    L2 -->|Miss| L3[L3 cache]
    L3 -->|Miss| RAM[Main memory]
    L1 -->|Hit| R[Data available]
    L2 -->|Hit| R
    L3 -->|Hit| R
    RAM --> R
```

This is a simplified lookup path, not an exact implementation of all CPUs. A cache hit means requested data is present at that level; a miss means it is not. Some architectures also use an L4 cache; there is no universal three-level limit. CPU registers and cache are normally volatile, as is ordinary RAM; SSD storage is non-volatile. VRAM refers to graphics memory, not a generic abbreviation for volatile RAM. KiB and MiB are binary units (1024 bytes and 1024 KiB respectively).

Kitchen analogy: cache is the countertop, RAM is the cupboard, SSD is the warehouse. Retrieving the same ingredient from the countertop is usually quicker than retrieving it from the cupboard. The amount retrieved need not differ.

### 5. Instruction set architecture (ISA)

The ISA defines machine instructions and the architectural interface visible to software. x86-64 (also called amd64) and ARM64 (AArch64) are different ISAs. CPU microarchitecture is the implementation of an ISA, not the same concept.

A binary compiled for x86-64 Linux does not automatically execute natively on ARM64 Linux. An appropriate build, emulation or translation may be required. The lab reports x86_64 and support for 32-bit and 64-bit CPU operating modes; this alone does not establish that every 32-bit application is supported by the OS.

### 6. Virtualisation

Virtualisation allows virtual computers to run on physical infrastructure. A hypervisor manages virtual machines and their access to hardware resources. Hardware extensions such as Intel VT-x assist virtualisation.

```mermaid
flowchart TD
    A[Guest applications] --> G[Guest operating system]
    G --> V[Virtual hardware]
    V --> H[Hypervisor]
    H --> P[Physical CPU, memory and devices]
```

WSL 2 uses a managed lightweight VM with a Linux kernel. Its guest CPU topology is not proof of the host's exact physical allocation or performance. The lab reported Microsoft as the hypervisor vendor. This is also why controlling the host's management plane is a significant security boundary.

### 7. NUMA (Non-Uniform Memory Access)

In some systems, processors have closer access to some regions of main memory than others. A NUMA node groups CPUs and memory by locality. Local memory generally has lower access latency than remote memory in a NUMA system. NUMA nodes are not necessarily one-to-one with physical sockets.

```mermaid
flowchart LR
    A[Node 0 CPUs] --- M0[Node 0 local RAM]
    B[Node 1 CPUs] --- M1[Node 1 local RAM]
    A <-->|Interconnect| B
```

Our WSL guest reports a single NUMA node with logical CPUs 0–7. This does not establish the host's physical NUMA arrangement.

### 8. CPU vulnerability reporting

CPU security issues can require kernel, microcode, firmware or hypervisor mitigations. `lscpu` exposes the running Linux system's reported status for known vulnerabilities. A mitigation indicates a protective measure, not blanket immunity. 'Not affected' applies to the specific reported issue in the observed environment. 'Unknown' means status cannot be established from the available information. A virtual guest may not know the host's full mitigation state.

The memory protection concept from LAB-001 relates to confidentiality (unauthorised reads), integrity (unauthorised changes) and availability (crashes or disruption). CPU vulnerability reports alone do not constitute a complete security audit.

## Real-world example

For a cloud deployment, evaluate actual workload requirements rather than choosing a server solely by GHz or vCPU count. Check the architecture of software and container images, the available logical CPUs, and the provider's hardware and resource-sharing model. A database workload may be sensitive to cache and NUMA locality. Benchmark actual workloads before making performance claims.

## My explanation without notes

These are learner responses from the 1 December closed-book assessment, lightly edited for spelling and clarity; instructor corrections are separate.

| Topic | Learner's demonstrated reasoning | Instructor clarification |
|---|---|---|
| OS and firmware | A server can execute instructions through firmware without an OS; an OS is needed for memory allocation and protection. | Bare-metal execution is not limited to firmware. |
| Memory | The saved paragraph survives; unsaved work in volatile memory is lost when power is removed. | The working memory in this example is RAM, not VRAM; the saved paragraph is on non-volatile storage. |
| Cores and scheduling | Four tasks execute simultaneously; context switching allows all eight to progress. | The scheduler selects runnable work and context switching implements the transition. |
| Program and process | One calculator program and three processes for three independent instances. | A program is the stored instruction set; processes are the running instances. |
| Software vs hardware threads | Not all eight software threads execute simultaneously; switching allows progress over time. | Four available contexts in the question limit simultaneous scheduled execution to four. |

Result: 5/5 accepted independently, with terminology corrections. This demonstrates recall of earlier concepts, not mastery of newly introduced topics.

## What I still don't understand / topics to reinforce

| Initial misconception | Corrected understanding | Evidence |
|---|---|---|
| More software threads means more simultaneous execution | Work demand is distinct from hardware execution capacity. | Initially missed on 25 November; independently recalled on 1 December. |
| Equal logical CPU counts imply equal performance | SMT contexts share resources; independent physical cores differ. | Initially missed; subsequent guided answers correct. |
| Cache is faster because KB is smaller than GB | Capacity and access latency are separate measurements. | Corrected after explanation; independent recall pending. |
| More cores or a higher frequency automatically makes a task faster | Task divisibility, instructions per cycle and other workload factors matter. | Guided assessment passed; revisit independently. |

Next review: 2 December 2026 (recall of newly studied material). LAB-002 remains paused until this foundation is consolidated. See the revision log for later review targets; no future lessons have been scheduled by this document.

## References

- Primary learning evidence: classroom discussion, 25 November and 1 December 2026.
- [Practical CPU inspection](../labs/LAB-001-practical-001-cpu-inspection.md).
- [Operating system fundamentals](LAB-001-operating-system-fundamentals.md).
- Local command reference: `man lscpu` (if manual pages are installed).
