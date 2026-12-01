# Revision Log

Day 1 is the date a topic is first studied. Review without notes before marking a result.

| Topic | Start date | Day 1 | Day 2 | Day 4 | Day 7 | Day 14 | Day 30 | Next review |
|---|---|---|---|---|---|---|---|---|
| Operating systems | 2026-11-24 | U | R | — | — | — | — | 2026-12-07 |
| CPU cores, processes, threads and scheduling | 2026-11-25 | U/X | — | — | R | — | — | 2026-12-08 |
| CPU topology, logical CPUs and SMT | 2026-12-01 | U/X | — | — | — | — | — | 2026-12-02 |
| Clock frequency and cache hierarchy/latency | 2026-12-01 | U | — | — | — | — | — | 2026-12-02 |
| ISA, virtualisation, NUMA and CPU security reports | 2026-12-01 | U | — | — | — | — | — | 2026-12-02 |
| Practical CPU inspection (`lscpu`) | 2026-12-01 | P | — | — | — | — | — | 2026-12-02 |
| WSL password recovery and sudo | 2026-12-01 | P | — | — | — | — | — | 2026-12-02 |
| Kernel responsibilities and fault isolation | 2026-12-01 | U | — | — | — | — | — | 2026-12-02 |
| System calls and permission checks | 2026-12-01 | U | — | — | — | — | — | 2026-12-02 |
| CPU protection rings and root vs kernel mode | 2026-12-01 | U/X | — | — | — | — | — | 2026-12-02 |
| Kernel release and Linux distribution | 2026-12-01 | U/P | — | — | — | — | — | 2026-12-02 |
| Device drivers and loadable kernel modules | 2026-12-01 | U/X | — | — | — | — | — | 2026-12-02 |
| Kernel module security implications | 2026-12-01 | U/X | — | — | — | — | — | 2026-12-02 |
| Practical kernel/distribution/module inspection | 2026-12-01 | P | — | — | — | — | — | 2026-12-02 |

Legend: I = Introduced; U = Understood; P = Practised; R = Retained; X = Needs revision; — = Not attempted. Combined marks indicate initial understanding with an identified gap (U/X) or understanding and practical execution (U/P). Guided correction is not independent retention.

## Assessment and revision history

- 24 November: LAB-001 completed after guided revision. Initial multiple-choice results were previously recorded in the classroom as 7/7, 4/7 and 3/3 after guidance; the first two scores are prior classroom records rather than independently reverified quiz logs.
- 25 November: Day 2 LAB-001 recall accepted 3/3 with minor terminology clarification and follow-up on memory security. CPU supplement started; confusion about work demand versus execution capacity remained.
- 26–30 November: No study session recorded in this classroom. Day 4 and Day 7 OS checkpoints were not completed on schedule.
- 1 December, morning: Closed-book recall accepted 5/5 with no hints or multiple-choice support. This was Day 8 for operating systems (late Day 7 review) and Day 7 for CPU supplement concepts. Terminology corrections: RAM vs VRAM, stored program vs process, bare-metal execution vs firmware. Newly introduced hardware topics were assessed with a mixture of guided and independent responses. SMT and cache latency remain priority topics for independent recall. CPU inspection and password recovery were executed; reproduction without notes not yet assessed.
- 1 December, second session: SMT recall partial, then correct logical CPU count explanation after clarification. Cache latency recall accepted (proximity identified; reinforce memory technology). These were same-day reviews, not Day 2 retention checkpoints. LAB-002 covered seven topic groups, all accepted with some guided corrections. Three practical exercises (`uname -r`, `cat /etc/os-release`, `lsmod`) executed successfully. Session exceeded 30 minutes; exact active duration not measured. System-call tracing deferred. Independent retention and weekly closed-book assessment pending.

## Review targets (not calendar events)

The following are target dates based on the original Day 1 convention. They do not create study events or approve future lessons; incorporate them into the relevant approved weekly sprint.

| Topic group | Day 2 | Day 4 | Day 7 | Day 14 | Day 30 |
|---|---|---|---|---|---|
| OS fundamentals (24 Nov) | 25 Nov | 27 Nov (missed) | 30 Nov (late: reviewed 1 Dec) | 7 Dec | 23 Dec |
| CPU supplement (25 Nov) | 26 Nov (missed) | 28 Nov (missed) | 1 Dec (completed) | 8 Dec | 24 Dec |
| New CPU topics and practical work (1 Dec) | 2 Dec | 4 Dec | 7 Dec | 14 Dec | 30 Dec |
| LAB-002 kernel, user space and modules (1 Dec) | 2 Dec | 4 Dec | 7 Dec | 14 Dec | 30 Dec |

Next session priority: closed-book recall of SMT resource sharing, cache latency, root vs CPU privilege, device driver/module distinctions, and silent kernel compromise. Verify understanding and independent command interpretation before further progression. Practical system-call tracing remains outstanding.
