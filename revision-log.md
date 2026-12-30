# Revision Log

Day 1 is the date a topic is first studied. Review without notes before marking a result.

| Topic | Start date | Day 1 | Day 2 | Day 4 | Day 7 | Day 14 | Day 30 | Next review |
|---|---|---|---|---|---|---|---|---|
| Operating systems | 2026-11-24 | U | R | — | — | U/X (CPU scheduling) | — | 2026-12-08 |
| CPU cores, processes, threads and scheduling | 2026-11-25 | U/X | — | — | R | — | — | 2026-12-08 (early Day 14: U/X on 7 Dec) |
| CPU topology, logical CPUs and SMT | 2026-12-01 | U/X | R/X | U/X | R | — | — | 2026-12-14 (target) |
| Clock frequency and cache hierarchy/latency | 2026-12-01 | U | R/X (cache only) | U/X (cache only) | R (cache hits/misses only) | — | — | 2026-12-14 (target; clock not retested) |
| ISA, virtualisation, NUMA and CPU security reports | 2026-12-01 | U | — | — | — | — | — | 2026-12-06 (catch-up) |
| Practical CPU inspection (`lscpu`) | 2026-12-01 | P | — | — | — | — | — | 2026-12-06 (catch-up) |
| WSL password recovery and sudo | 2026-12-01 | P | — | — | — | — | — | 2026-12-06 (catch-up) |
| Kernel responsibilities and fault isolation | 2026-12-01 | U | U/X (kernel recall) | R (resource management) | R (fault isolation only) | — | — | 2026-12-14 (target) |
| System calls and permission checks | 2026-12-01 | U | R | — | R | — | — | 2026-12-14 (target) |
| CPU protection rings and root vs kernel mode | 2026-12-01 | U/X | R | — | R | — | — | 2026-12-14 (target) |
| Kernel release and Linux distribution | 2026-12-01 | U/P | R/P | — | — | — | — | 2026-12-07 |
| Device drivers and loadable kernel modules | 2026-12-01 | U/X | X | R | U/X | — | — | 2026-12-10 (EOD) |
| Kernel module security implications | 2026-12-01 | U/X | R | — | — | — | — | 2026-12-07 |
| Practical kernel/distribution/module inspection | 2026-12-01 | P | R/P/X | R (dependencies only) | U/X (dependencies only) | — | — | 2026-12-10 (EOD) |
| Terminal, shell and kernel distinctions | 2026-12-02 | U | R | R (late: 7 Dec) | — | — | — | 2026-12-08 |
| Shell identification and environment variables | 2026-12-02 | U/P | R/P (environment only) | R (late: 7 Dec; environment only) | — | — | — | 2026-12-08 |
| Commands, options and positional operands | 2026-12-02 | U/X | R | — | — | — | — | 2026-12-05 |
| PATH, aliases and absolute executable paths | 2026-12-02 | U/X/P | R/X/P | R (late: 7 Dec; PATH/absolute path only) | — | — | — | 2026-12-08 |
| Exit status and command separation | 2026-12-02 | U/X/P | R/P | R (late: 7 Dec) | — | — | — | 2026-12-08 |
| System call tracing and file descriptors | 2026-12-03 | P/X | R/X (return vs exit; FD gap) | U/X (late: 7 Dec) | — | — | — | 2026-12-09 or 10 (catch-up EOD) |
| Command resolution and WSL Python diagnosis | 2026-12-03 | U/P/X | — | R (late: 7 Dec; command recall only) | — | — | — | 2026-12-09 (target) |
| LAB-004 filesystem hierarchy, paths and permissions | 2026-12-07 | U/P/X | — | — | U/P/X (late: 15 Dec) | — | — | 2026-12-20 (target; brief catch-up next session) |
| LAB-004 account identity, UID/GID and groups | 2026-12-07 | U/P/X | — | — | R/X (late: 15 Dec; account vs home only) | — | — | 2026-12-20 (target; UID/GID/groups still open) |
| LAB-004 procfs, sysfs, devices and logs | 2026-12-09 | U/P/X | — | — | U/X (15 Dec; partial) | — | — | 2026-12-22 (Day 14 target) |
| LAB-004 WSL boot and kernel/distribution | 2026-12-15 | U/P/X | — | — | — | — | — | 2026-12-16 (Day 2 target) |
| LAB-005 file identity, links and unlinking | 2026-12-29 | U/P/X | R/X (symlink replacement pending) | — | — | — | — | 2027-01-01 |
| LAB-005 timestamps and allocated storage | 2026-12-29 | U/P | R/X (allocation units pending) | — | — | — | — | 2027-01-01 |
| LAB-005 inode capacity and storage inspection | 2026-12-29 | U/P | R/X (scope precision) | — | — | — | — | 2027-01-01 |
| LAB-005 file search, grep and pipelines | 2026-12-29 | U/P/X | R/X (path scope) | — | — | — | — | 2027-01-01 |
| LAB-005 command accuracy and troubleshooting | 2026-12-29 | U/P/X | R/X (7/10 syntax; 2/5 full scenarios) | — | — | — | — | 2027-01-01 |

Legend: I = Introduced; U = Understood; P = Practised; R = Retained; X = Needs revision; — = Not attempted. Combined marks indicate mixed results within a topic group or understanding and practical execution. Guided correction is not independent retention. R indicates independent recall at the stated checkpoint, not permanent mastery.

## Assessment and revision history

- 24 November: LAB-001 completed after guided revision. Initial multiple-choice results were previously recorded in the classroom as 7/7, 4/7 and 3/3 after guidance; the first two scores are prior classroom records rather than independently reverified quiz logs.
- 25 November: Day 2 LAB-001 recall accepted 3/3 with minor terminology clarification and follow-up on memory security. CPU supplement started; confusion about work demand versus execution capacity remained.
- 26–30 November: No study session recorded in this classroom. Day 4 and Day 7 OS checkpoints were not completed on schedule.
- 1 December, morning: Closed-book recall accepted 5/5 with no hints or multiple-choice support. This was Day 8 for operating systems (late Day 7 review) and Day 7 for CPU supplement concepts. Terminology corrections: RAM vs VRAM, stored program vs process, bare-metal execution vs firmware. Newly introduced hardware topics were assessed with a mixture of guided and independent responses. SMT and cache latency remain priority topics for independent recall. CPU inspection and password recovery were executed; reproduction without notes not yet assessed.
- 1 December, second session: SMT recall partial, then correct logical CPU count explanation after clarification. Cache latency recall accepted (proximity identified; reinforce memory technology). These were same-day reviews, not Day 2 retention checkpoints. LAB-002 covered seven topic groups, all accepted with some guided corrections. Three practical exercises (`uname -r`, `cat /etc/os-release`, `lsmod`) executed successfully. Session exceeded 30 minutes; exact active duration not measured. System-call tracing deferred. Independent retention and weekly closed-book assessment pending.
- 2 December, Day 2 revision: Six of ten theory topics independently recalled, two guided, two need revision. CPU topology, cache latency, rings, syscalls, distribution differences and kernel-level security accepted. SMT resource sharing, kernel responsibilities, cache miss terminology and built-in vs loadable drivers need reinforcement. Three of three commands independently recalled and executed according to submitted outputs. Module dependency interpretation separately flagged X after reversed answers and a guided correct choice. Clock frequency, ISA, NUMA, virtualisation, lscpu and password recovery not independently retested. Fault isolation not separately retested. Strace deferred.
- 2 December, LAB-003: Learner requested continuation despite incomplete LAB-002 retention. Initial theory and guided exercises covered terminal/shell distinction, shell identification, environment, command syntax, PATH, aliases, absolute paths, exit statuses and separation. Two troubleshooting incidents resolved (TRB-002 and TRB-003). Correctly recalled 127 on same day. Six practical groups attempted; `command -v python3` output not submitted. No independent retention score assigned for new material. Combined Day 2 assessment records both sessions separately. Active duration not measured; intended study duration exceeded.

- 3 December: LAB-003 Day 2 recall 6/7 concepts (absolute path accepted conceptually, version flag omitted); independent practical recall 2/3, command lookup guided. TRB-004 diagnosed Windows Python accessible through WSL, native python3 unresolved. Strace 6.13 ran successfully; write trace obtained; interpretation required reinforcement.
- 4 December: Targeted LAB-002 Day 4 recall 4/6 conceptually accepted; SMT guided, cache clarification partly due to instructor wording. Kernel responsibilities, built-in vs loaded drivers, dependency direction independently recalled. Trace return value vs application exit distinguished; descriptor terminology incomplete. Remaining CPU and other untested topics stay open.

- 5–6 December: No classroom study recorded; weekly assessment deferred to 7 December.
- 7 December: WEEK-001 closed-book assessment: 13/18 (72.2%) independently correct; five partial/guided. LAB-001 3/5, LAB-002 3/6, LAB-003 7/7. Corrections provided; independent retention of OS responsibilities/CPU scheduling, concurrency vs parallelism, module dependencies, trace interpretation and built-in vs loadable drivers remains pending. CPU scheduling was not independently recalled even after hints. Previously untested topics remain open.
- 7 December: LAB-004 introduced filesystem hierarchy, paths, directory permissions, account records, UID/GID, groups and least privilege. Practised read-only directory and identity inspection. Directory write permission, supplementary group count and group password placeholder required correction. Full navigation sequence and grep no-match status not independently verified. LAB-004 incomplete; no retention score assigned. Actual active duration not measured.
- 7 December: Revised Week 02 approved: main lessons 12:30–13:00; EOD reinforcement Tue/Thu/Fri 20:30–20:45 EAT; Wednesday evening church; target LAB-008 by Saturday 12 December and 90% independent recall on Sunday. Planned targets are not actual results.

- 9 December: Catch-up recall sampled concurrency, CPU scheduling, module dependency direction, built-in/loadable drivers, and trace interpretation. Four of five concepts accepted independently; descriptor/trace interpretation needed correction. LAB-004 practical work continued with configuration, logs, temporary directories, procfs, sysfs and device nodes. Retention of untaught/untested topics not assumed.
- 15 December: LAB-004 initial study and guided practical completed. Theory recall 4/10, final practical command recall 3/5, sticky bit follow-up 1/1: 8/16 independently accepted (50%, reconstructed from classroom responses). Corrections and guided retries excluded from independent score. Relative paths, kernel versus distro checks, integrity, group/permission details and procfs lifecycle need reinforcement. Explicit pwd and post-exit procfs verification still pending. Device numbering was not independently retested. LAB-005 not started. Previous weekly sprint targets were not met; no new schedule approved.

- 29 December: Post-Christmas closed-book recovery covering LAB-001–004: 5/10 (50%) fully correct independently, 9/10 after reinforcement. Logical CPU count/concurrency partially recalled; scheduling guided. Cache hierarchy, root vs CPU rings, kernel module dependency direction, historical logs vs procfs and kernel/distro commands accepted. Exit status vs syscall result, command resolution, relative paths and sticky bit required reinforcement. Some of these had successful same-day retries. Prior review checkpoints with no recorded evidence remain open.
- 29 December: LAB-005 main study and guided practical (brief initial concept 15 Dec). Created/renamed/copied disposable files; observed hard-link counts, dangling symlink and inode reuse, stat timestamp changes, df storage/inode capacity, find file-type filters and a count pipeline. Discussed grep, safe recursive operations, release rollback and open deleted logs; not all were executed. Same-day command drills exposed path, scope, spelling and pipeline gaps; no separate independent score claimed. Active duration not measured. Five short command-recall reminders created for 30 Dec–3 Jan at 06:40 EAT, Sunday cumulative review; no generic annual schedule.
- 30 December: LAB-005 Day 2 assessment: theory 8/10, command accuracy 7/10, written incidents 2/5; 17/25 (68%) strict independent recall. Overall 80% target not met. Command selection recognised 10/10 (diagnostic only): 2 path/scope errors, 1 filename typo. Corrected chat formatting misunderstanding was not a shell error. Relative paths, command -v, stat, mkdir -p, ln/ln -s, cp/mv and grep pipeline were correctly recognised; some full invocations required correction. Symlink replacement and 512-byte allocation calculation, precision and complete investigation explanations need reinforcement. No live practical troubleshooting or new lab claimed. LAB-005 learning complete; retention revision required.

## Review targets (not calendar events)

The following are target dates based on the original Day 1 convention. They do not create study events or approve future lessons; incorporate them into the relevant approved weekly sprint.

| Topic group | Day 2 | Day 4 | Day 7 | Day 14 | Day 30 |
|---|---|---|---|---|---|
| OS fundamentals (24 Nov) | 25 Nov | 27 Nov (missed) | 30 Nov (late: reviewed 1 Dec) | 7 Dec (partial) | 23 Dec |
| CPU supplement (25 Nov) | 26 Nov (missed) | 28 Nov (missed) | 1 Dec (completed) | 8 Dec | 24 Dec |
| New CPU topics and practical work (1 Dec) | 2 Dec (partial) | 4 Dec | 7 Dec | 14 Dec | 30 Dec |
| LAB-002 kernel, user space and modules (1 Dec) | 2 Dec (partial) | 4 Dec (targeted) | 7 Dec | 14 Dec | 30 Dec |
| LAB-003 shell and terminal (2 Dec) | 3 Dec (partial) | 5 Dec (late: 7 Dec, sampled) | 8 Dec | 15 Dec | 31 Dec |
| System call tracing / WSL diagnosis (3 Dec) | 4 Dec (partial trace recall) | 6 Dec | 9 Dec | 16 Dec | 1 Jan 2027 |
| LAB-004 filesystem and identity introduction (7 Dec) | 8 Dec | 10 Dec | 13 Dec (late assessment 15 Dec) | 20 Dec | 5 Jan 2027 |
| LAB-004 procfs, sysfs, devices and logs (9 Dec) | 10 Dec | 12 Dec | 15 Dec (partial) | 22 Dec | 7 Jan 2027 |
| LAB-004 boot/kernel/distro (15 Dec) | 16 Dec | 18 Dec | 21 Dec | 28 Dec (late: sampled 29 Dec) | 13 Jan 2027 |
| LAB-005 file management (29 Dec main teaching) | 30 Dec (68% overall) | 1 Jan 2027 | 4 Jan | 11 Jan | 27 Jan |

Next session priority: reinforce LAB-005 symlink resolution, allocated storage calculation, precise paths/scope and complete incident investigation, alongside prior sticky-bit and system-call/exit-status gaps. Command drills scheduled only until Sunday 3 January; review before approving the next weekly plan. Previously untested topics remain open (clock frequency, ISA, virtualisation, NUMA, CPU security reports, lscpu reproduction, password recovery, module security, command syntax and WSL Python diagnosis, UID/GID/groups, device numbering). Overdue entries in the table are intentional outstanding targets, not evidence of completion; the 29 Dec recovery entry records sampled late recall without retroactively marking checkpoints completed. Review targets do not create new calendar events.
