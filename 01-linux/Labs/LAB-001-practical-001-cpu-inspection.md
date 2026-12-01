# LAB-001 — Practical 001: CPU Inspection

Date: 1 December 2026  
Environment: Debian, WSL 2 on Windows; Intel Core i7-8665U model reported by the guest  
Status: Executed and interpreted with instructor guidance; independent reproduction pending

## Objective

Use a read-only Linux command to inspect CPU topology, identify logical CPUs, and interpret the reported cache, virtualisation, NUMA and security information. Distinguish observed data from theoretical conclusions.

## Environment setup

The Debian distribution was already running in WSL 2. Password recovery was completed separately (see [TRB-001](../troubleshooting/TRB-001-wsl-password-recovery.md)). Root access is not needed for CPU inspection. Workplace username, hostname and Windows user path are omitted for public documentation.

## Commands I executed

```bash
lscpu
```

`lscpu` displays CPU architecture information from sources available to Linux. It does not change CPU settings.

## Expected result

A report containing CPU architecture, processor identity, online logical CPUs, topology, cache, virtualisation, NUMA and vulnerability status. In a virtual environment the report may reflect guest-visible rather than host-physical topology.

## Actual result

The following is a transcription of the learner's output. Long flag lists and several vulnerability lines are omitted to focus on the lesson; this is not an exhaustive security inventory.

```text
Architecture:                x86_64
  CPU op-mode(s):            32-bit, 64-bit
  Address sizes:             39 bits physical, 48 bits virtual
  Byte Order:                Little Endian
CPU(s):                      8
  On-line CPU(s) list:       0-7
Vendor ID:                   GenuineIntel
  Model name:                Intel(R) Core(TM) i7-8665U CPU @ 1.90GHz
    CPU family:              6
    Model:                   142
    Thread(s) per core:      2
    Core(s) per socket:      4
    Socket(s):               1
    Stepping:                12
    BogoMIPS:                4224.01
    [Flags omitted]
Virtualization features:
  Virtualization:            VT-x
  Hypervisor vendor:         Microsoft
  Virtualization type:       full
Caches (sum of all):
  L1d:                       128 KiB (4 instances)
  L1i:                       128 KiB (4 instances)
  L2:                        1 MiB (4 instances)
  L3:                        8 MiB (1 instance)
NUMA:
  NUMA node(s):              1
  NUMA node0 CPU(s):         0-7
Vulnerabilities:
  Gather data sampling:      Not affected
  Ghostwrite:                Not affected
  Indirect target selection: Mitigation; Aligned branch/return thunks
  Meltdown:                  Not affected
  Mmio stale data:           Mitigation; Clear CPU buffers; SMT Host state unknown
  Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:                Mitigation; Enhanced / Automatic IBRS; IBPB conditional; PBRSB-eIBRS SW sequence; BHI SW loop, KVM SW loop
  Srbds:                     Unknown: Dependent on hypervisor status
  [Other vulnerability entries omitted]
```

### Interpretation

| Field | Finding |
|---|---|
| Architecture | x86-64 instruction set; 32-bit and 64-bit CPU modes reported. |
| CPU(s) | Eight logical CPUs visible to the guest, numbered 0–7 and online. |
| Socket(s) | One reported socket. |
| Core(s) per socket | Four reported cores. |
| Thread(s) per core | Two hardware contexts per reported core. |
| Model frequency | 1.90 GHz in the model string; not a live frequency measurement. |
| L1i/L1d | Four instances each, 32 KiB per instance. |
| L2 | Four instances, 256 KiB each. |
| L3 | One instance, 8 MiB. |
| VT-x | Intel virtualisation extension reported. |
| Hypervisor | Microsoft; confirms a virtualised environment in this context. |
| NUMA | One guest-visible node containing CPUs 0–7. |
| Vulnerabilities | Mixed reported statuses; some depend on the hypervisor or host. |

Topology calculation: 1 socket × 4 cores/socket × 2 threads/core = 8 logical CPUs. The report is consistent with four cores exposing two hardware threads each; it does not prove exclusive access to those host cores.

### Assessment evidence

- Learner calculated eight contexts but initially called them eight cores; corrected to eight logical CPUs.
- Independently calculated 2 sockets × 8 cores × 2 threads = 16 cores and 32 logical CPUs for a hypothetical server.
- Correctly identified the effects of disabling SMT after guidance; no actual configuration change performed.
- Correctly identified clock cycles, cache hits, ISA compatibility, hypervisor role, local NUMA access and vulnerability mitigation in choice-based assessments.
- Cache latency explanation required instructor correction; independent retention is pending.

## Errors and troubleshooting

No error occurred while running `lscpu`. The preceding password problem was separate and was not necessary to solve in order to run this read-only command. The primary interpretation error was conflating logical CPUs with physical cores.

## What I learned

CPU topology describes the available execution contexts, not a guarantee of performance. Logical CPUs may share physical resources; CPU cache capacity does not measure access latency. A guest operating system can report a virtual topology and may have incomplete visibility into host security mitigations.

## Independent reproduction

- [x] Executed `lscpu` and supplied actual output.
- [x] Interpreted topology with instructor feedback.
- [ ] Reproduce and explain the output without notes.
- [ ] Independently explain SMT and cache latency in a new scenario.

Next review: 2 December 2026. See [CPU notes](../Notes/CPU-architecture-and-execution-fundamentals.md) and the repository revision log.
