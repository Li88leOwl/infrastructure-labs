# Day 003 and Day 004 — Retention assessment

Dates: 3–4 December 2026
Duration: active study time not measured
Closed book: requested for first attempts; later retries guided
Status: Completed for topics tested; weekly assessment pending

## 3 December — LAB-003 Day 2 theory

| Topic | Learner answer / evidence | Result |
|---|---|---|
| Terminal, shell, kernel | Interface to input commands, shell translates instructions, kernel provides resource access | Independent; clarified enforcement |
| Command syntax | Correctly identified ls, -la, /etc; mixed up individual flags in unscored bonus | Independent main question; -l long format, -a includes hidden entries |
| Environment | Case sensitivity and named configuration value | Independent |
| PATH | Selected Node 24 instead of earlier Node 22; selected PHP 8.2 after hint | Guided |
| Absolute path | Selected /usr/local/bin/php but omitted --version | Concept retained; exact command incomplete |
| Exit status | echo $?, 0 success, 127 command not found | Independent |
| Separation | Correct semicolon example, explanation of two commands | Independent |

Classroom score: 6/7 (85.7%) conceptual recall. Exact-command completeness for absolute paths requires reinforcement. Scores assess different material from the LAB-002 Day 2 result and should not be treated as directly comparable.

## 3 December — Practical exercises

- `printenv HOME SHELL USER PATH`: independently recalled and executed. Output confirmed configured Bash and mixed Linux/Windows PATH; identifiers and detailed workplace paths omitted.
- `command -v python3`: not independently recalled; syntax recovered after guidance. Lookup failed with status 1; Windows executable resolved and ran. See TRB-004.
- `ls /infrastructure-labs-test ; echo $?`: independently reproduced, with expected missing-directory error and status 2.

Independent practical recall: 2/3 (66.7%). All three exercises attempted and diagnostic outcomes obtained. No claim of independent command lookup mastery.

## 3–4 December — System call tracing

`strace` 6.13 verified, successful write observed (see LAB-002 practical 002). Initial interpretation confused stderr with a failed syscall. Correct multiple-choice answer after guidance: write succeeded, program exited 1. This closes the outstanding practical, not its independent retention requirement.

## 4 December — LAB-002 Day 4 targeted recall

| Topic | Learner answer / evidence | Result |
|---|---|---|
| SMT | Initially preferred 8 physical cores x 2 threads over 16 x 1; corrected understanding that second hardware thread shares resources and does not necessarily improve throughput | Guided; still priority |
| Cache hits/misses | Initially called L3 hit only, citing earlier teaching about missing all levels; correctly counted one miss and one hit after clarification | Clarified; instructor ambiguity contributed |
| Kernel responsibilities | Identified kernel and explained resource exhaustion affecting other apps | Independent |
| Built-in drivers vs modules | Explained two integration methods and lsmod scope | Independent; lsmod can list drivers implemented as loaded modules |
| Module dependencies | Correctly identified br_netfilter depends on bridge, bridge depends on stp; verbal rule had right/right typo | Independent |
| System call interpretation | Correctly distinguished bytes written and exit status, but confused process with processor and omitted explicit stderr identification | Conceptual recall accepted; descriptor terminology needs revision |

Classroom score: 4/6 (66.7%) conceptual recall; all six accepted after reinforcement/clarification. This is not a formal exam grade or permanent mastery. System call interpretation is not fully independent at the detailed terminology level. The learner clarified that B, not C, was intended on the intermediate SMT multiple-choice question; the original server comparison was still incorrect.

## Knowledge gaps and follow-up

SMT resource sharing, per-level cache hits/misses, PATH ordering, `command -v`, complete absolute-path commands, descriptor 2 and return value/exit status distinctions. Clock frequency, ISA, NUMA, virtualisation, CPU security reports, lscpu and WSL password recovery were not independently retested in these sessions. Weekly closed-book assessment remains pending.

Next revision targets: 5 December (LAB-003 Day 4); 6 December (weekly review and system-call tracing Day 4); 7 December (LAB-002 Day 7). Targets are not new calendar events or approved future lessons.

## Result
Initial coverage of LAB-001 through LAB-003; outstanding tracing exercise now practised. Progression to LAB-004 permitted with continued reinforcement. No LAB-004 result recorded in this assessment.
