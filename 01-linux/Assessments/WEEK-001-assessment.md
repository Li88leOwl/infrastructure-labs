# WEEK-001 — Assessment

Date: 7 December 2026 (catch-up for 6 December)
Duration: Not measured; the combined classroom session exceeded the intended 30 minutes.
Closed book: Yes (classroom instructions; not independently proctored)
Scope: LAB-001 through LAB-003. LAB-004 is excluded.

## Theory questions

| # | Topic | Question | First attempt |
|---|---|---|---|
| 1 | OS responsibilities | Can a computer function without an OS? Name three OS responsibilities. | Partial |
| 2 | CPU topology | Calculate physical cores and logical CPUs for 2 sockets, 8 cores/socket, 2 hardware threads/core. | Correct |
| 3 | SMT | Compare 8 cores with SMT and 16 cores without SMT for a CPU-intensive parallel workload, assuming comparable cores. | Correct |
| 4 | Cache hierarchy | Data is absent from L1/L2 and present in L3. Identify hits and misses. | Correct |
| 5 | Scheduling | Can 8 runnable software threads execute simultaneously on 4 cores with one hardware thread each? | Partial |
| 6 | Fault isolation | Why can a browser crash without bringing down the OS, unlike a serious kernel failure? | Correct |
| 7 | Privilege rings | Does `sudo ls /root` run its application code in Ring 0 or Ring 3? | Correct |
| 8 | Access control | Who checks permission when `cat /etc/shadow` attempts to access the file? | Correct |
| 9 | Module dependencies | Interpret the dependency direction for kvm_intel, kvm and irqbypass in lsmod output. | Guided |
| 10 | System calls | Interpret `write(2, "Disk full\n", 10) = 10` followed by exit status 1. | Partial |
| 11 | Shell and terminal | Distinguish terminal, shell and kernel; explain why closing a terminal does not shut down the OS. | Correct |
| 12 | Environment | Explain the different results of `$shell` and `$SHELL`. | Correct |
| 13 | PATH | Choose PHP 8.2 or 8.5 given `/usr/bin:/usr/local/bin:/bin`. | Correct |
| 14 | Absolute path | Execute PHP 8.5 without modifying PATH. | Correct |
| 15 | Command resolution | Identify how `python3` resolves without executing it. | Correct |
| 16 | Exit status | Explain `$?`, 0, 2 in the ls example, and 127. | Correct |
| 17 | Command separation | Correct `ls /etc echo $?` and explain the error. | Correct |
| 18 | Drivers | Can absence from lsmod prove that a storage driver is missing? | Partial |

## Practical exercises

This was a closed-book assessment. Commands were recalled in writing rather than executed. Practical execution is not scored separately. Earlier practical evidence is recorded in the lab and troubleshooting records.

## My answers

Paraphrased from the learner's classroom responses, except where code is shown verbatim:

1. A computer can function without an OS using firmware. Named GUI, memory allocation and memory protection as OS responsibilities; CPU scheduling was not independently recalled.
2. 16 physical cores, 32 logical CPUs.
3. The 16-core server has more physical execution capacity; hardware threads share core resources.
4. Two level-specific misses and one L3 hit; no RAM access required for that lookup.
5. Not all eight threads execute at the same time; mentioned context switching but also described simultaneous execution and equal time allocation.
6. Browser runs in user space; a kernel failure affects critical system functions.
7. Ring 3; privilege boundaries still apply.
8. Kernel checks access permissions through system calls.
9. Stated the right-to-left rule but contradicted the dependency direction initially; corrected both relationships after prompting.
10. Associated descriptor 2 with failure and identified the byte count; did not independently distinguish the write result from the process exit status. Correctly identified return value -1 after reinforcement.
11. Terminal is the input/output interface; shell handles commands; kernel manages resources and access boundaries. Closing the terminal does not shut down the OS.
12. Variable names are case-sensitive; SHELL identifies Bash in the example.
13. PHP 8.2, because its directory is first in PATH.
14. `/usr/local/bin/php --version`
15. `command -v python3`
16. `$?` is the execution status; 0 success, 2 failure in the example, 127 command not found.
17. `ls /etc ; echo $?` — a separator is needed.
18. Absence from lsmod does not prove absence of a driver; initially described drivers as built in. Correctly identified loaded driver modules after a follow-up.

## Corrections

- An OS commonly manages CPU scheduling, memory allocation/protection, devices and other resources. A GUI is optional. Firmware can run without a general-purpose OS.
- Concurrency is not necessarily parallelism. Four hardware execution contexts can execute at most four software threads simultaneously in the stated scenario. Scheduling shares CPU time; equal time is not guaranteed.
- In lsmod's Used by column, the named modules use the module on the left. kvm_intel uses kvm; kvm uses irqbypass in the example.
- Descriptor 2 identifies stderr. The third argument is the requested byte count; return value 10 means 10 bytes written successfully. Return value -1 signals write failure (with errno). Process exit status 1 is distinct from the syscall result.
- SHELL normally identifies the configured login shell, not necessarily the current shell.
- Exit status 2 is command-specific; it is not a universal error category.
- lsmod lists currently loaded kernel modules, including driver modules. Built-in drivers are not listed.

## Knowledge gaps

- OS responsibilities, particularly CPU scheduling.
- Concurrency versus parallelism and scheduling.
- Kernel module dependency direction.
- System call return values versus file descriptors and process exit status.
- Built-in versus loadable drivers.

## Topics to revisit

8 December: OS/CPU scheduling, concurrency, LAB-003 spaced recall.
10 December (EOD): Module dependencies, built-in versus loadable drivers and trace interpretation.
11 December (EOD): Revisit any remaining gaps, including concurrency and permissions.
13 December: Closed-book reassessment of the five gaps.

Previously untested CPU topics and practical reproduction remain open. This assessment is not evidence of complete Linux mastery.

## Result

Score: 13/18 (72.2%) independently correct; 5/18 partial or guided. Corrections were provided for all five gaps; successful guided retries were recorded where attempted. CPU scheduling was not independently recalled, and guided corrections do not establish retention.

| Lab | Independent | Score |
|---|---:|---:|
| LAB-001 | 3/5 | 60% |
| LAB-002 | 3/6 | 50% |
| LAB-003 | 7/7 | 100% |

Next revision date: 8 December 2026.

LAB-004 may continue alongside targeted revision. LAB-004 remains incomplete.
