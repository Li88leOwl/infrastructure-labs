# Day 2 — LAB-002 Revision and LAB-003 Assessment

Date of session: 2026-12-02  
Duration: Exceeded planned 30 minutes; active duration not measured.  
Closed book: LAB-002 recall requested without notes; LAB-003 initial learning and guided assessment (not a closed-book retention test).  
Scores are classroom records based on answers and submitted outputs, not formal exam grades.

## LAB-002 — Theory questions and learner answers

| Topic | Learner answer (summarised) | Outcome / correction |
|---|---|---|
| CPU topology | 16 logical CPUs remain with SMT disabled | R: correct |
| SMT performance | Attributed performance to context switching; then explained shared physical resources after hint | U/X: SMT does not double execution resources; performance depends on workload |
| Cache latency | RAM farther from CPU | R: accepted; technology and access path also matter |
| Cache miss | Process lacks requested resource | X: requested data/instruction absent from a particular cache level |
| Kernel responsibilities | Memory allocation slot; kernel after hint; integrity risk identified | U/X: kernel manages competing resources; memory isolation also protects confidentiality and availability |
| CPU rings | sudo application runs in Ring 3, OS permissions distinct from CPU privileges | R |
| System calls | Requests access through syscalls and permissions | R: kernel enforces permissions |
| Distribution vs kernel | Different libraries despite same kernel | R |
| Built-in drivers vs modules | lsmod shows currently loaded modules; incorrectly thought built-in driver appears; B after multiple-choice | X: built-in code is not separately listed by lsmod |
| Kernel security | Silent compromise/data collection, corruption or crashes possible | R: kernel privileges make compromise severe |

Result: 6/10 independently retained (60%); 2/10 guided recall; 2/10 need revision. No claim of durable long-term mastery.

## LAB-002 — Practical exercises

All three commands recalled independently and submitted outputs matched expected results:

| Command | Submitted result | Outcome |
|---|---|---|
| `uname -r` | `6.18.33.2-microsoft-standard-WSL2` | R/P |
| `cat /etc/os-release` | Debian GNU/Linux 13.5 (trixie) | R/P |
| `lsmod` | 15 loaded modules | R/P |

Command execution: 3/3 (100%). This is not a measure of independent output interpretation.

### Separate practical interpretation assessment

Learner reversed dependency direction for `kvm`/`kvm_intel` and `bridge`/`br_netfilter`, then correctly selected `intel_rapl_msr` uses `intel_rapl_common` with multiple-choice guidance. Correct reading: the named module in the Used by column uses the module in the first column. Flag X; excluded from the ten-topic theory denominator.

## LAB-003 — Initial assessment and practical exercises

| Topic | Learner answer or observation | Outcome |
|---|---|---|
| Terminal vs kernel | Closing terminal does not stop the kernel; terminal is an app | U; purpose broadened |
| Shell identification | -bash, /bin/bash; lowercase variable corrected | P, guided troubleshooting |
| Command syntax | Initially called `-r` argument; correctly distinguished `ls -l /home` after reinforcement | U/X |
| Environment variables | Submitted HOME, SHELL, USER, PATH | P |
| PATH search order | Selected `/usr/local/bin/python3` correctly | U; reason supplied by instructor |
| Absolute executable path | Initially gave default `python3 --version`; later `/usr/bin/php --version` correct after explanation | U/X |
| Exit status | Submitted 0 for successful uname, 2 for failed ls; independently answered 127 for command not found | U/P |
| Command separation | Passed `echo` as operand, then attempted to execute `$?`; corrected to `ls /direcodoo; echo $?` | U/X/P |

No aggregate retention score for LAB-003: the learner was studying new material and received guidance. Six practical exercise groups were attempted; command resolution incomplete (`command -v python3` output missing). Two troubleshooting incidents documented separately.

## Knowledge gaps / topics to revisit

1. SMT resource sharing and workload-dependent performance.
2. Cache miss definition and kernel responsibilities.
3. Built-in drivers vs loadable modules and dependency direction.
4. Options vs positional operands, absolute paths, command separation, parameter expansion.
5. Independent recall of shell inspection and environment commands.

## Result and next revision

LAB-002: practical command recall passed; retention incomplete. LAB-003: initial learning and guided practicals completed with one outstanding lookup; independent retention pending. `strace` remains deferred from LAB-002. Weekly closed-book assessment remains pending.

Day 4 for LAB-002: 2026-12-04. Day 2 for LAB-003: 2026-12-03, review target only. These are not calendar events or approved future lessons. Weekly review target: 2026-12-06.
